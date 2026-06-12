# Research: sources/linux/drivers/media/platform/mediatek/mdp/mtk_mdp_core.c

## Purpose
Provides the legacy MediaTek MDP platform driver: DT component discovery, workqueue setup, V4L2 device registration, VPU watchdog handling, runtime PM clock control, and module registration.

## Important APIs/Data Structures
Defines DT matches for the root MDP device and child components. Exposes global debug level `mtk_mdp_dbg_level` and component list helpers `mtk_mdp_register_component`/`mtk_mdp_unregister_component`.

## Control Flow
Probe allocates `struct mtk_mdp_dev`, initializes locks/lists, discovers component nodes from old child-node layout or sibling layout, initializes components, creates job/watchdog workqueues, registers V4L2 and mem2mem device state, obtains the VPU platform device, registers a VPU reset handler, sets DMA segment size, and enables runtime PM. Remove unwinds the reverse order. Runtime PM suspend/resume toggles all component clocks.

## Dependencies
Depends on OF platform data, V4L2 device core, vb2 DMA-contig, MediaTek VPU APIs, workqueues, runtime PM, and component/m2m modules.

## Integration Points
The mem2mem frontend is registered through `mtk_mdp_register_m2m_device`. VPU reset callbacks mark all contexts as error through `mtk_mdp_ctx_state_lock_set`.

## Risks
Component discovery must match DT topology; old-DTS support changes the parent node used for scanning. Watchdog handling marks all contexts error, so one VPU reset affects every open file handle. Error paths must keep workqueue, VPU device, and component cleanup balanced.

## Test/Build Signals
Probe success logs `mdp-%d registered successfully`, `/dev/video2` registration from the m2m path, VPU watchdog registration success, and clean runtime suspend/resume without leaked clocks.
