# Research: sources/linux/include/drm/ttm/ttm_device.h

## Purpose
Defines the TTM device container and driver callback table that bind core buffer-object management to a specific DRM device implementation.

## Important APIs/Data Structures
`struct ttm_global` tracks global dummy page, device list, and BO count. `struct ttm_device_funcs` supplies callbacks for TT create/populate/unpopulate/destroy, eviction policy, move, resource delete/swap/release notification, IO memory reserve/free/PFN, and ptrace-style memory access. `struct ttm_device` stores managers, pool, LRU state, delayed work, and accounting.

## Control Flow
A driver initializes `ttm_device` with callbacks and memory managers, creates BOs against it, lets TTM call driver hooks during population, moves, eviction, and IO mapping, then prepares hibernation or finalizes device state on teardown.

## Dependencies
Depends on TTM allocation/resource/pool headers, workqueues, lists, spinlocks, DMA/addressing types, and driver-supplied placement/BO structures.

## Integration Points
Integrates driver-specific memory movement and hardware IO aperture handling with the generic TTM BO/resource framework.

## Risks
Callback contracts are strict: `ttm_tt_destroy` must not recurse into itself, moves must handle multihop correctly, and manager/pool lifetime must outlive BOs using them.

## Test/Build Signals
Build signals are driver callback table compatibility. Runtime signals include successful device init/fini, BO count accounting, swapout/hibernation success, IO reserve/free balance, and correct eviction behavior.
