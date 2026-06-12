# Research: sources/linux/tools/testing/selftests/sync/sw_sync.h

## Purpose
This header declares a small userspace abstraction around software sync timelines and fences for sync selftests.

## Important APIs/data structures
- Uses include guard `SELFTESTS_SW_SYNC_H`.
- Declares timeline functions `sw_sync_timeline_create`, `sw_sync_timeline_is_valid`, `sw_sync_timeline_inc`, and `sw_sync_timeline_destroy`.
- Declares fence functions `sw_sync_fence_create`, `sw_sync_fence_is_valid`, and `sw_sync_fence_destroy`.

## Control flow
The header has no control flow. It provides function prototypes implemented by local sync helper sources.

## Dependencies
The abstraction depends on kernel sw_sync support through the implementation file and file-descriptor based sync fence APIs.

## Integration points
Sync test modules include this header to create timelines, advance them, create fences, validate descriptors, and destroy resources.

## Risks
The comment notes sw_sync is intended for testing and should not be compiled into production kernels. Tests depending on these prototypes will fail at runtime if sw_sync support or device access is unavailable.

## Test/build signals
Build signal is successful compilation of sync helper and test sources against these prototypes. Runtime signal is valid timeline/fence descriptors and successful fence operations in `sync_test`.
