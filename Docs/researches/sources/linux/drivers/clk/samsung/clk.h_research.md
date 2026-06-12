# Research: sources/linux/drivers/clk/samsung/clk.h

## Purpose
This header defines the Samsung common-clock data model and registration API used across Samsung clock drivers. It turns CMU descriptions into a consistent set of descriptor structs, helper macros, and function prototypes.

## Important APIs/Data Structures
- `struct samsung_clk_provider` is the central runtime object shared with `clk.c`.
- Descriptor structs include `samsung_fixed_rate_clock`, `samsung_fixed_factor_clock`, `samsung_mux_clock`, `samsung_div_clock`, `samsung_gate_clock`, `samsung_pll_clock`, and `samsung_cpu_clock`.
- `struct samsung_cmu_info` is the high-level bundle used by newer Samsung CMU drivers to register an entire clock domain in one call.
- Macros such as `FRATE`, `FFACTOR`, `MUX`, `DIV`, `GATE`, `PLL`, and `CPU_CLK` provide compact static initializers for those descriptors.

## Control Flow
There is no runtime logic here. The header shapes how SoC source files declare clock topology and how `clk.c` and `clk-pll.c` consume those declarations to perform registration, lookup publication, PM integration, and optional auto-gating configuration.

## Dependencies
- Pulls in Linux clock-provider and regmap headers.
- Includes Samsung-local `clk-pll.h` and `clk-cpu.h` so PLL and CPU-clock descriptors can be embedded in the shared CMU contract.

## Integration Points
- Included by both Samsung generic helpers and SoC-specific clock description files.
- Establishes the interface boundary for `samsung_clk_register_*()`, `samsung_cmu_register_one()`, `samsung_clk_extended_sleep_init()`, and related helpers.
- Serves as the schema for static descriptor tables in files such as `clk-s3c64xx.c` and `clk-s5pv210.c`.

## Risks
- Because this header acts as the shared schema, field changes cascade through many Samsung clock drivers.
- Macro-based initializers improve brevity but can hide parameter-order mistakes in large clock tables.
- `struct samsung_cmu_info` contains optional and architecture-specific fields, so partial initialization bugs are possible if callers assume defaults incorrectly.

## Test/Build Signals
- Strongest signal is compile-time: mismatched initializer types or missing fields break many dependent drivers immediately.
- Runtime validation is indirect and happens through the helper implementations in `clk.c` and `clk-pll.c`.
