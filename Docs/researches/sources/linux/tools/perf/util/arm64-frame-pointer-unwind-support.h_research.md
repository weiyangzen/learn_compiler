# Research: sources/linux/tools/perf/util/arm64-frame-pointer-unwind-support.h

## Purpose
Declares the Arm64 leaf-frame caller recovery helper used by perf callchain/unwind code.

## Important APIs/Data Structures
The single public API is `get_leaf_frame_caller_aarch64()`, returning a `u64` instruction pointer from a `perf_sample`, `thread`, and user-callchain index.

## Control Flow
The header contains no control flow. It provides forward declarations for `struct perf_sample` and `struct thread` so users can call the helper without pulling in the implementation headers.

## Dependencies
It depends only on `<linux/types.h>` for `u64` and on callers providing the actual perf sample/thread definitions.

## Integration Points
It is the narrow interface between generic callchain handling and the Arm64-specific frame-pointer workaround implemented in the matching `.c` file.

## Risks
The API contract does not document error encoding; callers must know that the implementation returns zero for disabled/unavailable cases and may return an unwind error value cast to `u64`.

## Test/Build Signals
Build signal is successful inclusion from callchain-related code without circular dependencies. Runtime validation belongs to the implementation and should cover samples with and without PC/SP user registers.
