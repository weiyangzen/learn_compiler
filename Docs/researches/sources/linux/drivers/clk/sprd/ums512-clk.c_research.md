# Research: sources/linux/drivers/clk/sprd/ums512-clk.c

## Purpose
This file is the full UMS512 clock description for the Spreadtrum/Unisoc common clock framework. It declares PLLs, fixed-factor derivatives, muxes, dividers, gates, and per-domain descriptor tables, then exposes them through one platform driver.

## Important APIs/Data Structures
`struct sprd_clk_common`, `struct sprd_clk_desc`, and `struct clk_hw_onecell_data` are the core containers. The file relies heavily on `SPRD_PLL_*`, `SPRD_SC_GATE_*`, `SPRD_MUX_CLK_DATA`, `SPRD_COMP_CLK_DATA`, and `SPRD_DIV_CLK_HW` macros to materialize clocks. `sprd_ums512_clk_ids[]` binds DT compatibles to descriptor blocks.

## Control Flow
Most of the file is static data construction. Clocks are grouped into PMU gates, analog PLL groups, AP/AON/MM/GPU domains, and peripheral gate domains. Probe is small: `ums512_clk_probe()` fetches the matched `sprd_clk_desc`, calls `sprd_clk_regmap_init()`, then registers the onecell provider with `sprd_clk_probe()`.

## Dependencies
The file depends on Linux clock-provider helpers, the Spreadtrum local headers `common.h`, `composite.h`, `div.h`, `gate.h`, `mux.h`, and `pll.h`, plus `dt-bindings/clock/sprd,ums512-clk.h` for stable clock IDs.

## Integration Points
Integration is entirely DT-driven through many compatibles such as `sprd,ums512-gc-pll`, `sprd,ums512-ap-clk`, and `sprd,ums512-mm-gate-clk`. Consumers address clocks by the binding IDs stored in the onecell arrays.

## Risks
The file is table-heavy and easy to break with bad parent ordering, wrong register offsets, or mismatched ID indexes. Several clocks are marked `CLK_IGNORE_UNUSED` or `CLK_IS_CRITICAL` by macro flags, so a wrong flag can create either power regressions or boot failures. There is very little runtime validation beyond descriptor selection.

## Test/Build Signals
Build integration is the `module_platform_driver(ums512_clk_driver)` registration and the exported OF match table. Good signals are successful compilation against the UMS512 binding header, DT probe on each compatible block, and runtime registration of the expected onecell clock counts per descriptor.
