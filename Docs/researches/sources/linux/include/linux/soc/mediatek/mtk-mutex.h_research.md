# Research: sources/linux/include/linux/soc/mediatek/mtk-mutex.h

## Purpose
Defines the MediaTek display/MDP mutex API used to synchronize hardware pipeline components and start-of-frame sources.

## Important APIs/Data Structures
`enum mtk_mutex_mod_index` enumerates MDP/display modules that can be attached to a mutex. `enum mtk_mutex_sof_index` exposes SOF selection. Opaque `struct mtk_mutex` is managed through get/put, prepare/unprepare, add/remove component, enable/disable, CMDQ enable, acquire/release, and module/SOF write helpers.

## Control Flow
A pipeline driver gets and prepares a mutex, adds required components, selects module/SOF bits, enables and acquires it for a transaction, then releases, disables, removes components, and unprepares it.

## Dependencies
Depends on MediaTek DDP component IDs, regmap/device types, and optional CMDQ packet use via `void *pkt`.

## Integration Points
MediaTek DRM and MDP drivers use mutexes to coordinate hardware blocks so register updates become active in the intended frame or job.

## Risks
Module indexes must match SoC-specific hardware tables. Missing teardown can leave stale components attached. CMDQ and direct paths must not race on the same mutex.

## Test/Build Signals
Build signals are MediaTek display/MDP users compiling. Runtime signals include successful mutex acquisition, pipelines starting once, and no stuck mutex during suspend/resume or atomic commits.
