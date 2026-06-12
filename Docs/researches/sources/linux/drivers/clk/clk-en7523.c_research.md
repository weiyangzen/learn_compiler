# Research: sources/linux/drivers/clk/clk-en7523.c

## Purpose
Implements clock and reset control for Airoha EN7523/EN7581 and EcoNet EN751221-family SCU blocks, exposing mostly fixed-rate derived clocks plus PCIe clock control and reset-controller services.

## Important APIs/data structures
- `struct en_clk_desc` describes how to derive a clock from SCU base-rate selectors and divider fields.
- `struct en_clk_soc_data` binds SoC-specific clock count, PCIe ops, and initialization routine.
- `struct en_rst_data` adapts reset bank offsets and logical ID maps into `reset_controller_dev`.
- Helpers `en7523_get_base_rate()`, `en7523_get_div()`, `en7523_register_clocks()`, `en7581_register_clocks()`, and `en751221_register_clocks()` build the exported clocks.

## Control flow
- `en7523_clk_probe()` allocates a onecell provider using the matched SoC descriptor, then delegates hardware setup to the SoC-specific `hw_init()` routine.
- EN7523 and EN7581 derive fixed rates by reading selector/divider registers and registering `clk_hw_register_fixed_rate()` outputs; PCIe is modeled as a custom gate clock with SoC-specific enable sequencing.
- EN751221 derives fewer clocks and uses hardware ID detection to pick SPI and GSW base rates.
- Reset registration maps logical reset IDs through lookup tables into bank/bit positions and exposes assert, deassert, status, and OF translation callbacks.
- The platform driver is registered at `arch_initcall()` time, indicating these clocks/reset lines are needed early.

## Dependencies
- MMIO and, for some variants, syscon regmap lookup by compatible string.
- DT bindings for clock IDs and reset IDs across three SoC families.
- Generic CCF fixed-rate registration plus reset-controller framework.

## Integration points
- Matches `airoha,en7523-scu`, `airoha,en7581-scu`, and `econet,en751221-scu`.
- Exposes a DT clock provider and a reset controller from the same SCU block.
- PCIe consumers depend on the custom enable/unprepare sequencing to get reference clocks and reset timing right.

## Risks
- Most exported clocks are snapshotted as fixed-rate values from boot-time registers, so later firmware or hardware changes will not be reflected dynamically.
- PCIe enable sequencing is highly platform-specific and encoded in imperative register toggles and sleeps; wrong assumptions here can break link training subtly.
- Several registration helpers log and continue on individual clock failures, which preserves partial functionality but can hide incomplete providers.

## Test/build signals
- No dedicated unit tests are present.
- Build/runtime signals include the early `arch_initcall()`, successful OF provider registration, and reset-controller registration per SoC variant.
