# Research: sources/linux/drivers/soc/mediatek/mtk-mutex.c

## Purpose
This file implements the MediaTek display/MDP mutex driver. Hardware mutexes synchronize display and media pipeline components and define start-of-frame sources for display paths.

## Important APIs/Data Structures
`struct mtk_mutex` represents an individual mutex handle. `struct mtk_mutex_ctx` stores shared MMIO, clock, CMDQ register data, and ten mutex handles. `struct mtk_mutex_data` supplies per-SoC module maps, optional MDP module maps, SOF tables, register layout flags, and clock behavior. Exported APIs include `mtk_mutex_get()`, `mtk_mutex_put()`, `mtk_mutex_prepare()`, `mtk_mutex_add_comp()`, `mtk_mutex_remove_comp()`, enable/disable/acquire/release helpers, CMDQ enable, and direct MOD/SOF write helpers.

## Control Flow
Probe initializes ten mutex handles, loads SoC data from the device-tree match, optionally gets a clock, maps registers, reads optional CMDQ client register data, and stores driver state. Clients claim a mutex, prepare the clock, add display or MDP components, configure SOF for output components, enable/acquire/release the hardware mutex, then remove components and put the handle.

## Dependencies
The driver depends on MMIO, clocks, platform device matching, CMDQ helpers, polling, and DDP component IDs. It is built under `CONFIG_MTK_MMSYS` according to the Makefile.

## Integration Points
MediaTek DRM and MDP drivers call exported mutex APIs to synchronize pipelines. The compatible table covers display mutexes and VPP/MDP mutex variants for MT2701 through MT8365.

## Risks
Per-SoC module indexes are dense hardware mappings; an incorrect index can set the wrong module bit. `mtk_mutex_get()` uses a simple claimed flag without explicit locking, so callers must avoid racing claims. SOF selection differs by SoC and output, especially for newer DP/DPI/DSI paths.

## Test/Build Signals
Build with `CONFIG_MTK_MMSYS`. Runtime signals include successful mutex probe, no clock failures where clocks are required, successful acquire polling, and correct display or MDP pipeline synchronization without frame-start mismatches.
