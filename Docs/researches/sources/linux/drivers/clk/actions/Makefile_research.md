# Research: sources/linux/drivers/clk/actions/Makefile

## Purpose
Builds the reusable Actions Owl clock framework object and the SoC-specific CMU drivers for S500, S700, and S900.

## Important APIs/Data Structures
- Kbuild object groups: `obj-$(CONFIG_CLK_ACTIONS) += clk-owl.o`, `clk-owl-y += ...`.
- Reusable object list: `owl-common.o`, `owl-gate.o`, `owl-mux.o`, `owl-divider.o`, `owl-factor.o`, `owl-composite.o`, `owl-pll.o`, `owl-reset.o`.
- SoC object gates: `obj-$(CONFIG_CLK_OWL_S500)`, `obj-$(CONFIG_CLK_OWL_S700)`, `obj-$(CONFIG_CLK_OWL_S900)`.

## Control Flow
If `CONFIG_CLK_ACTIONS` is enabled, Kbuild links the helper sources into one aggregate object, `clk-owl.o`. Separate per-SoC objects are then added if their respective symbols are set. That split lets all SoCs reuse the same CCF/regmap/reset primitives while keeping tables and platform-driver registration local to each SoC file.

## Dependencies
- Consumes the config symbols defined in `actions/Kconfig`.
- Relies on the top-level `drivers/clk/Makefile` to enter the directory.
- Requires the helper source files to export consistent symbols and macros used by the SoC files.

## Integration Points
- `clk-owl.o` is the shared library layer used by `owl-s500.c`, `owl-s700.c`, and `owl-s900.c`.
- The SoC objects register OF-compatible platform drivers that call into the shared helpers.
- Build aggregation means ABI mismatches among helper headers and C files surface at link time inside this subtree.

## Risks
- Any missing helper in `clk-owl-y` can create unresolved references across all Actions SoC drivers.
- Because the shared helpers are compiled unconditionally under `CLK_ACTIONS`, API changes in one helper affect every SoC simultaneously.
- Ordering errors are unlikely but symbol export mistakes can break the monolithic `clk-owl.o` link.

## Test/Build Signals
- Successful build produces `clk-owl.o` plus any enabled SoC objects.
- `COMPILE_TEST` of the subtree exercises interface consistency between macros in headers and helper implementations.
- Runtime signals come from the SoC probe paths reaching `owl_clk_regmap_init`, reset controller registration, and `owl_clk_probe`.
