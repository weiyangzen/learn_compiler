# Research: sources/linux/drivers/soc/qcom/rpmh-internal.h

## Purpose
`rpmh-internal.h` defines the shared internal contracts between the high-level RPMh client cache (`rpmh.c`) and the Resource State Coordinator/TCS hardware driver (`rpmh-rsc.c`). It centralizes TCS sizing constants, controller state structures, and internal function prototypes.

## Important APIs/Data Structures
The main structures are `struct tcs_group`, `struct rpmh_request`, `struct rpmh_ctrlr`, `struct rsc_ver`, and `struct rsc_drv`. `struct tcs_group` describes a set of Trigger Command Sets by type, mask, offset, command capacity, active request slots, and sleep/wake slot bitmap. `struct rpmh_request` wraps a `struct tcs_request`, payload array, completion pointer, device pointer, and ownership flag. `struct rpmh_ctrlr` holds cached sleep/wake requests, cache lock, dirty bit, and batch cache. `struct rsc_drv` combines MMIO bases, controller ID/version, PM notifiers, TCS groups, in-use bitmap, locks, wait queue, embedded RPMh controller, device pointer, and version-specific register offsets.

Function prototypes define the private boundary: `rpmh_rsc_send_data()`, `rpmh_rsc_write_ctrl_data()`, `rpmh_rsc_invalidate()`, `rpmh_rsc_write_next_wakeup()`, `rpmh_tx_done()`, and `rpmh_flush()`.

## Control Flow
The header has no executable flow. It establishes the ownership and locking model used by the C files: active-only transfers stash request pointers in `tcs_group.req`, mark bits in `rsc_drv.tcs_in_use`, trigger hardware, and complete through `rpmh_tx_done()`. Sleep/wake state uses `tcs_group.slots` and `rpmh_ctrlr` caches that are flushed during low-power entry.

## Dependencies
The header includes bitmap and waitqueue support plus `<soc/qcom/tcs.h>` for public TCS request and command definitions. It is included by `rpmh.c` and `rpmh-rsc.c`.

## Integration Points
This file is the integration point between software request caching and hardware TCS programming. It also documents lock ordering: when both controller lock and cache lock are held, `drv->lock` precedes `cache_lock`. The embedded `struct rpmh_ctrlr client` lets child RPMh consumers find controller state through their parent `rsc_drv`.

## Risks
Structure layout and constant limits must match assumptions in both C files and hardware capabilities. `MAX_CMDS_PER_TCS`, `MAX_TCS_PER_TYPE`, and derived slot counts bound arrays and bitmaps; increasing hardware capacity beyond these limits would require coordinated changes. The header exposes internal prototypes only, so external code should not depend on it. Lock-order comments are important for deadlock avoidance.

## Test/Build Signals
Successful build of `rpmh.c` and `rpmh-rsc.c` validates this header’s declarations. Runtime validation is indirect through RPMh active and sleep/wake transactions completing correctly. There are no module declarations or tests because this is an internal header.
