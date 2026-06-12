# Research: sources/linux/arch/arm64/boot/dts/freescale/imx95-clock.h

## Purpose
This header assigns numeric clock IDs for the i.MX95 platform. It covers fixed/PLL clock sources, CCM root clocks, selector-style clock controls, and a small CGC-style tail section. The comment states the source indices should match i.MX95 SCMI firmware, so the file is part of the Linux-to-firmware clock identifier contract.

## Important APIs/data structures
The file exports 176 `#define` constants and one anchor macro:

- Source clocks `IMX95_CLK_32K` through `IMX95_CLK_EXT2`.
- `IMX95_CCM_NUM_CLK_SRC` with value `41`, used as the base offset for later root clocks.
- Root clocks such as `IMX95_CLK_LPI2C1`, `IMX95_CLK_A55`, `IMX95_CLK_NPU`, `IMX95_CLK_USDHC3`, and `IMX95_CLK_XSPISLVROOT`.
- Selector/control IDs such as `IMX95_CLK_SEL_EXT`, `IMX95_CLK_SEL_A55C0` ... `IMX95_CLK_SEL_TEMPSENSE`.
- `IMX95_CLK_GPU_CGC` as the last exported clock control identifier.

The important structural pattern is offset composition:

- Raw sources are hard-coded from `1` to `40`.
- All later roots are derived from `IMX95_CCM_NUM_CLK_SRC + N`.
- Selector IDs continue the same arithmetic sequence from a later offset.

## Control flow
There is no runtime control flow. The file behaves as a generated-style constant table:

- Include guard `__CLOCK_IMX95_H` gates inclusion.
- The preprocessor expands symbolic clock names to integers.
- Consumers rely on the numbering scheme rather than executing code.

The only internal logic is the ordinal layout: source IDs first, then derived/root IDs, then selector IDs.

## Dependencies
- No direct includes.
- External dependency on the documented SCMI firmware numbering contract.
- External dependency on DTS bindings, clock drivers, and firmware interfaces that must interpret each ID identically.

## Integration points
- ARM64 DTS files referencing i.MX95 clocks in `clocks`, `assigned-clocks`, or similar properties.
- Clock controller and SCMI code that maps these Linux-visible IDs to firmware-managed clocks.
- Peripheral nodes across AON, wakeup, display, HSIO, NETC, NPU, VPU, and DDR subsystems.

The `SEL_*` identifiers indicate integration beyond simple peripheral roots, covering mux or general-purpose selection controls for CPU and DRAM sources.

## Risks
- Any mismatch with SCMI firmware numbering would compile cleanly but misroute clocks at runtime.
- Sparse reserved holes such as `IMX95_CLK_RESERVED20`..`23` document ABI gaps; deleting or collapsing them would be unsafe.
- The mixed use of hard-coded source IDs and arithmetic offsets makes manual edits error-prone if insertions happen in the middle.
- There is no local indication of total valid range or sentinel beyond the last define.

## Test/build signals
- Syntax and inclusion are validated by ordinary kernel preprocessing and DT compilation.
- There are no assertions or generated checks in the file itself.
- Practical validation comes from successful platform boot, working peripheral clocks, and any driver paths that request the exported IDs without firmware rejection.
