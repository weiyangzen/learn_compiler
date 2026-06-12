# Research: sources/gcc/libsanitizer/tsan/tsan_sync.cpp

## Purpose
Implements ThreadSanitizer metadata management for synchronization objects and heap blocks. It is responsible for creating, recycling, resetting, and relocating `SyncVar` and `MBlock` records behind the shadow/meta mapping.

## Important APIs/Data Structures
- Key APIs/symbols: `SyncVar`, `Init`, `common_flags`, `Reset`, `MetaMap`, `AllocBlock`, `FreeBlock`, `FreeRange`, `ResetRange`, `ResetClocks`, `GetBlock`, `GetSync`, and 6 more.
- Build/feature gates: `SANITIZER_GO`.

## Control Flow
The flow allocates block metadata on heap events, lazily creates sync descriptors in `GetSync`, frees or resets metadata across ranges, and rewrites sync-object addresses when memory is moved. Large-range reset code uses page probing to avoid faulting in huge meta regions while still zeroing the mapping safely.

## Dependencies
Visible source dependencies: `"sanitizer_common/sanitizer_placement_new.h"`, `"tsan_sync.h"`, `"tsan_rtl.h"`, `"tsan_mman.h"`. Important compile/runtime gates: `SANITIZER_GO`.

## Integration Points
This code sits beneath mutex/atomic interception, allocator hooks, and Java heap movement support. It depends on `DenseSlabAlloc`, `tsan_platform` address translation, `tsan_rtl` stack capture for creation sites, and `tsan_mman` allocation helpers.

## Risks
Metadata lifetime errors here corrupt the entire race detector because every mutex, atomic, and heap block lookup depends on this map. The alignment assertions in `MoveMemory` show that the implementation has sharp edges when callers violate the meta-cell granularity contract.

## Test/Build Signals
Signals include sync-heavy tests, heap reuse tests, and stop-the-world memory-move paths. Compile-time compatibility with `MetaMap`, `SyncVar`, and allocator cache types is also a direct requirement.
