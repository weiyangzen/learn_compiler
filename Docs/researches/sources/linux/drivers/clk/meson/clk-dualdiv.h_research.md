# Research: sources/linux/drivers/clk/meson/clk-dualdiv.h

## Purpose
Defines the data model for Meson dual-divider clocks. This header lets SoC clock-controller files describe a hardware block that can either divide by a single counter or alternate between two divider/count pairs to synthesize a closer low-frequency output.

## Important APIs/Data Structures
- `struct meson_clk_dualdiv_param`
  - `n1`, `n2`: divider values.
  - `m1`, `m2`: count values controlling how long each divider is used.
  - `dual`: selects between single-divider and dual-divider mode.
- `struct meson_clk_dualdiv_data`
  - `n1`, `n2`, `m1`, `m2`, `dual`: `struct parm` register descriptors for the hardware fields.
  - `table`: pointer to the legal settings table used by the implementation.
- `extern const struct clk_ops meson_clk_dualdiv_ops` and `meson_clk_dualdiv_ro_ops`: runtime implementations supplied by `clk-dualdiv.c`.

## Control Flow
There is no runtime logic in the header. The intended usage flow is:
1. A SoC file declares a static settings table of `meson_clk_dualdiv_param`.
2. It fills a `meson_clk_dualdiv_data` with register-field metadata and the table pointer.
3. A `clk_regmap` instance references one of the exported dual-divider ops tables.
4. The implementation later interprets the structure to read, choose, and program hardware settings.

## Dependencies
- `<linux/clk-provider.h>` for `struct clk_ops`.
- `parm.h` for low-level register-field descriptions.
- Implementation counterpart in `clk-dualdiv.c`.

## Integration Points
- Included by SoC files such as AO or RTC/peripheral clock controllers that need precise 32 KHz generation.
- Works with `struct clk_regmap` from `clk-regmap.h` even though that wrapper is not directly included here.
- The table-based design allows hardware validation to live in the SoC file while the arithmetic and CCF glue stay reusable.

## Risks
- The header does not enforce sentinel termination or table correctness; malformed tables can cause bad matching behavior in the implementation.
- Because it exposes raw register-field descriptions, incorrect shift/width metadata will not be caught until runtime.
- Single and dual modes share the same structure, so consumers must understand which fields are meaningful on their hardware.

## Test/Build Signals
- Build coverage comes from inclusion in SoC clock-controller files and successful linkage with the exported ops from `clk-dualdiv.c`.
- Runtime signals depend on consumers correctly generating requested low-rate outputs and reporting consistent clock rates.
