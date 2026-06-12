# Research: sources/linux/drivers/soc/mediatek/mtk-mmsys.h

## Purpose
This private header defines common MMSYS register constants, route construction helpers, the route and driver-data structures, and the default routing table used by older MediaTek SoCs.

## Important APIs/Data Structures
`struct mtk_mmsys_routes` describes one hardware route as from component, to component, register address, mask, and value. `struct mtk_mmsys_driver_data` describes each MMSYS instance: clock driver, routes, reset data, VPPSYS flag, and mixer VSYNC length. `MMSYS_ROUTE()` adds compile-time checks that masks are nonzero and selections fit in their masks. `mmsys_default_routing_table` covers common BLS, OVL, OD, GAMMA, RDMA, DPI, DSI, and UFOE routes.

## Control Flow
The file has no functions, but its macro performs compile-time validation through build-bug expressions. Runtime control comes from `mtk-mmsys.c`, which consumes the structures and table.

## Dependencies
The header depends on DDP component IDs from public MediaTek display headers and Linux bit macros. It is included by `mtk-mmsys.c` and by SoC-specific MMSYS route headers.

## Integration Points
This is the central contract between route table headers and the common MMSYS driver. Older SoCs use `mmsys_default_routing_table` directly, while newer SoC headers define compatible tables using the same structures.

## Risks
Constants are low-level hardware register values; mistakes compile cleanly if they fit the mask but can misroute display paths. The default table is shared by multiple SoCs despite comments noting incomplete route information, so future changes need to consider MT2701 and MT2712 behavior.

## Test/Build Signals
Compile-time `MMSYS_ROUTE()` checks catch zero masks and out-of-mask values. Runtime validation requires display pipeline tests on SoCs using both default and SoC-specific tables.
