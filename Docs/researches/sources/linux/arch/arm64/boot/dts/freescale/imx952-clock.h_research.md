# Research: sources/linux/arch/arm64/boot/dts/freescale/imx952-clock.h

## Purpose
This header provides clock ID bindings for the i.MX952 SoC. It enumerates source clocks, peripheral/root clocks, GPR selector clocks, and CGC gate/control IDs for use by DTS consumers and firmware-aware clock management code.

## Important APIs/data structures
The file exports 199 macro definitions and is organized into explicit sections:

- `/* Clock Source */`: IDs `0` through `40`, including oscillators, PLL VCOs, PFDs, and external inputs.
- `/* Clock ROOT */`: IDs `41` through `170`, covering peripheral and subsystem roots such as `LPI2C`, `LPSPI`, `USDHC`, `A55`, `NPU`, `VPU`, `AUDMIX1`, and `GPT1`..`GPT4`.
- `/* Clock GPR SEL */`: IDs `171` through `178`, for source selection controls like `IMX952_CLK_GPR_SEL_A55C0` and `IMX952_CLK_GPR_SEL_DRAM`.
- `/* Clock CGC */`: IDs `179` through `197`, for block-level gates/controls such as `IMX952_CLK_CGC_HSIOUSB`, `IMX952_CLK_CGC_NETC`, and VPU sub-block clocks.

Important structural points:

- Unlike `imx95-clock.h`, the numbering is mostly explicit rather than offset from a single base macro.
- Reserved holes are preserved in both source and root sections, for example `IMX952_CLK_SRC_RESERVED20`, `IMX952_CLK_RESERVED1`, and `IMX952_CLK_RESERVED75`.
- The file extends beyond simple root clocks into selection and CGC domains, so it captures multiple layers of the clock-control surface.

## Control flow
No executable control flow exists. The file is a declarative identifier map:

1. DTS/C users include the header.
2. Symbolic names expand to integers at preprocess time.
3. Downstream clock frameworks or firmware interfaces interpret the IDs.

The section ordering provides the only internal logic: sources first, then roots, then selectors, then gates.

## Dependencies
- Self-contained with no includes.
- Depends on shared understanding between DTS, Linux clock code, and platform firmware regarding each numeric ID.
- The explicit GPR/CGC sections imply integration with more than one clock-management mechanism.

## Integration points
- i.MX952 device trees setting clock parents, consumers, or assigned rates.
- Clock controller and firmware layers for peripheral roots and higher-level mux/gate controls.
- Audio, display, camera, HSIO, NETC, NPU, VPU, and CPU subsystems referenced by the exported symbols.

## Risks
- Manual edits can easily corrupt numbering continuity because the file is long and mostly explicit.
- Reserved identifiers are ABI placeholders and should not be repurposed casually.
- Consumers may assume contiguous blocks by section; inserting values in the middle could break those assumptions.
- There is no local comment tying the numbers to a specific firmware revision.

## Test/build signals
- Kernel preprocessing and DT compilation validate syntax and visibility only.
- Real confidence comes from successful runtime clock requests and correct subsystem behavior on i.MX952 hardware.
- The clean section boundaries and monotonically increasing IDs are positive maintainability signals, but not semantic validation.
