# Research: sources/linux/drivers/clk/bcm/clk-sr.c

## Purpose
Defines Broadcom Stingray (`sr`) PLL and leaf-clock descriptors and binds them to either early DT init or a built-in platform driver, depending on the specific PLL block.

## Important APIs/Data Structures
- Static `iproc_pll_ctrl` blocks for `sr_genpll0`, `sr_genpll2`, `sr_genpll3`, `sr_genpll4`, `sr_genpll5`, `sr_lcpll0`, `sr_lcpll1`, and `sr_lcpll_pcie`.
- Companion `iproc_clk_ctrl` arrays describing each provider’s channels.
- Wrapper init functions for each PLL block plus the `sr_clk_dt_ids[]` match table.
- `sr_clk_probe()` dispatches through function pointers stored in OF match data.

## Control Flow
Most Stingray PLLs are registered through the built-in platform driver: probe looks up the compatible-specific init callback and that callback calls `iproc_pll_clk_setup()` on the device node. `sr_genpll3` is different: it still uses `CLK_OF_DECLARE` for early init. All rate logic, lock handling, and provider registration are delegated to the generic iProc PLL implementation.

## Dependencies
- `dt-bindings/clock/bcm-sr.h`.
- `clk-iproc.h` and the shared iProc implementation.
- Platform driver framework and `builtin_platform_driver`.

## Integration Points
- Compatible strings in `sr_clk_dt_ids[]` determine which PLL description is applied.
- Static flags show Stingray’s heavy use of always-on clocks, fractional NDIV, and software-override requirements.

## Risks
- The mixture of `CLK_OF_DECLARE` and platform-driver registration means bring-up order differs across PLL blocks.
- Descriptor data contains many repeated offsets with only bitfield changes; copy/paste mistakes would be hard to spot.
- Some leaf clocks omit `IPROC_CLK_AON`, so runtime disable behavior depends entirely on the accuracy of those flags.

## Test/Build Signals
- Build signal is the built-in platform driver plus one early `CLK_OF_DECLARE`.
- No local tests.
- Runtime signals are provider creation through `iproc_pll_clk_setup()` and probe failure if no OF match callback is found.
