# 16-bit ALU & Processing Core (Verilog)

A 16-bit ALU written in Verilog, designed for the Tiny Tapeout IHP flow as `tt_um_alu_bns`. The repository is based on the Tiny Tapeout workshop template.

![gds](https://github.com/ziadmokhtar1253-gif/ttihp-verilog-template/actions/workflows/gds/badge.svg)
![test](https://github.com/ziadmokhtar1253-gif/ttihp-verilog-template/actions/workflows/test/badge.svg)

## Features

- **16-bit carry-lookahead adder** built from four 4-bit CLA blocks.
- **16x16 combinational multiplier** that generates partial products and sums them into a 32-bit result.
- **Bitwise logic:** AND, OR, XOR.
- **Shift and popcount:** logical left/right shift by `B[3:0]`, and population count of `A`.
- **Comparator:** reports equal, greater-than, or less-than between `A` and `B`.

## Operations

| opcode | Operation |
|--------|-----------|
| `000`, `001` | 16-bit addition (CLA) |
| `010`, `011` | 16x16 multiplication (32-bit result) |
| `100` | Bitwise logic (selected by `sub_op`: AND / OR / XOR) |
| `101` | Shift (`sub_op` 00: left, 01: right) |
| `110` | Comparison |
| `111` | Popcount of `A` |

## Register Interface

Tiny Tapeout exposes only 8 input and 8 output pins, so operands are loaded one byte at a time and the 32-bit result is read out in bytes.

**Loading** (`uio_in[4]` = `ld`, `uio_in[7:5]` = `reg_sel`, data on `ui_in`):

| reg_sel | Target |
|---------|--------|
| `000` | `A[7:0]` |
| `001` | `A[15:8]` |
| `010` | `B[7:0]` |
| `011` | `B[15:8]` |
| `100` | Control: opcode `[2:0]`, sub-op `[4:3]`, carry-in `[5]` |
| `101` | Start: latch the result |

**Reading** (`uio_in[1:0]` = `read_sel`): selects which byte of the 32-bit result appears on `uo_out`. `uio_out[3]` shows Valid and `uio_out[2]` shows Cout.

## Structure

- `src/project.v`: top-level wrapper `tt_um_alu_bns`, loads operands byte by byte and controls the ALU.
- `alu_core`, `cla_adder_16bit`, `cla_4bit`, `wallace_tree_mult_16bit`, `logic_unit`, `shift_popcount_unit`, `comparator_unit`: the ALU submodules.

## Testing

Testbenches are included in the repository, and GitHub Actions runs the checks on every push.

---

## Workshop template notes

![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# Tiny Tapeout Verilog Project Template

- [Read the documentation for project](docs/info.md)

## What is Tiny Tapeout?

Tiny Tapeout is an educational project that aims to make it easier and cheaper than ever to get your digital and analog designs manufactured on a real chip.

To learn more and get started, visit https://tinytapeout.com.

## Set up your Verilog project

1. Add your Verilog files to the `src` folder.
2. Edit the [info.yaml](info.yaml) and update information about your project, paying special attention to the `source_files` and `top_module` properties. If you are upgrading an existing Tiny Tapeout project, check out our [online info.yaml migration tool](https://tinytapeout.github.io/tt-yaml-upgrade-tool/).
3. Edit [docs/info.md](docs/info.md) and add a description of your project.
4. Adapt the testbench to your design. See [test/README.md](test/README.md) for more information.

The GitHub action will automatically build the ASIC files using [LibreLane](https://www.zerotoasiccourse.com/terminology/librelane/).

## Enable GitHub actions to build the results page

- [Enabling GitHub Pages](https://tinytapeout.com/faq/#my-github-action-is-failing-on-the-pages-part)

## Resources

- [FAQ](https://tinytapeout.com/faq/)
- [Digital design lessons](https://tinytapeout.com/digital_design/)
- [Learn how semiconductors work](https://tinytapeout.com/siliwiz/)
- [Join the community](https://tinytapeout.com/discord)
- [Build your design locally](https://www.tinytapeout.com/guides/local-hardening/)

## What next?

- [Submit your design to the next shuttle](https://app.tinytapeout.com/).
- Edit [this README](README.md) and explain your design, how it works, and how to test it.
- Share your project on your social network of choice:
  - LinkedIn [#tinytapeout](https://www.linkedin.com/search/results/content/?keywords=%23tinytapeout) [@TinyTapeout](https://www.linkedin.com/company/100708654/)
  - Mastodon [#tinytapeout](https://chaos.social/tags/tinytapeout) [@matthewvenn](https://chaos.social/@matthewvenn)
  - X (formerly Twitter) [#tinytapeout](https://twitter.com/hashtag/tinytapeout) [@tinytapeout](https://twitter.com/tinytapeout)
  - Bluesky [@tinytapeout.com](https://bsky.app/profile/tinytapeout.com)
