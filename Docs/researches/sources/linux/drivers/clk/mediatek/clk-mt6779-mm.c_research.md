# Research: sources/linux/drivers/clk/mediatek/clk-mt6779-mm.c

## Purpose
This file implements the MT6779 multimedia MDP/DDP clock domain. It spans two gate banks and covers SMI, GALS, MDP, display, DSI/DPI/DBI, and HRT bandwidth-related clocks for the multimedia subsystem.

## Important APIs/Data Structures
Important structures are `mm0_cg_regs`, `mm1_cg_regs`, `mm_clks[]`, and `mm_desc`. The driver uses a `platform_device_id` table with `mtk_clk_pdev_probe()` rather than an OF-match-data simple-probe path.

## Control Flow
Probe resolves `mm_desc` from `clk_mt6779_mm_id_table`, then `mtk_clk_pdev_probe()` registers the gate banks and provider. Removal is handled by `mtk_clk_pdev_remove()`.

## Dependencies
It depends on shared gate helpers, MT6779 multimedia dt-bindings, and top-level parents such as `mm_sel`, `dpi0_sel`, and `f_f26m_ck`, all defined in the upstream MT6779 clock tree.

## Integration Points
This is the main multimedia leaf for MT6779 display and MDP clients. It translates selected top-level multimedia rates into dozens of gateable local clocks used by rendering, composition, routing, and external interface blocks.

## Risks
The gate table is large and heterogeneous, so localized failures are possible and can be hard to correlate with a specific entry. The platform-device-ID probe style also depends on stable device naming rather than only OF match data.

## Test/Build Signals
Strong signals are successful registration of both gate banks and healthy probe behavior across display/MDP consumers. Failures isolated to interfaces like DPI or DBI may indicate parent-specific issues rather than a broken whole domain.
