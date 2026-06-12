# Research: sources/linux/drivers/infiniband/sw/rdmavt/ah.c

## Purpose
This file implements rdmavt address-handle verbs: validation, create, destroy, modify, and query. It provides common AH behavior while allowing low-level drivers to add hardware-specific checks and notifications.

## Important APIs/Data Structures
Important functions are `rvt_check_ah()`, `rvt_create_ah()`, `rvt_destroy_ah()`, `rvt_modify_ah()`, and `rvt_query_ah()`. It operates on `struct rvt_ah`, `struct rvt_dev_info`, `rdma_ah_attr`, and device counters such as `n_ahs_allocated`.

## Control Flow
Validation queries the port, checks port bounds, static rate validity, GRH SGID index against the port GID table length, and then calls optional `driver_f.check_ah`. Create validates, reserves an AH under `n_ahs_lock`, copies attributes, and calls optional `notify_new_ah`. Destroy decrements the count and destroys copied AH attributes. Modify revalidates and replaces attributes. Query copies stored attributes out.

## Dependencies
It depends on RDMA AH accessors, `ib_query_port()`, rdmavt conversion helpers from `vt.h`, and low-level driver callback slots in `rvt_dev_info`.

## Integration Points
rdmavt users register these functions as RDMA core AH ops. Low-level drivers can participate through `check_ah` and `notify_new_ah` callbacks.

## Risks
`rvt_modify_ah()` assigns the attribute struct directly rather than using `rdma_copy_ah_attr()`, so ownership/lifetime expectations for nested AH data should be considered. Counter correctness relies on every successful create reaching destroy.

## Test/Build Signals
Signals include successful AH create/query/modify/destroy, rejection of invalid ports/rates/SGID indices, and low-level callback invocation when configured.
