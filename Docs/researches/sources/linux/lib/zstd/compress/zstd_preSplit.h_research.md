# Research: sources/linux/lib/zstd/compress/zstd_preSplit.h

## Purpose

`zstd_preSplit.h` declares the block pre-splitting API used by zstd compression. It exposes one function that analyzes a full 128 KiB block and returns a preferred split point based on heuristic effort level.

## Important APIs/Data Structures

- `ZSTD_SLIPBLOCK_WORKSPACESIZE` is defined as `8208`, the required minimum workspace size for the implementation.
- `ZSTD_splitBlock()` takes:
  - `blockStart` and `blockSize`
  - `level` from 0 to 4
  - caller-provided aligned `workspace`
  - `wkspSize`
- The function returns a `size_t` split position.

## Control Flow

The header documents the contract. The caller chooses a level, provides aligned workspace of at least `ZSTD_SLIPBLOCK_WORKSPACESIZE`, and passes a full 128 KiB block. The implementation in `zstd_preSplit.c` uses level 0 for a fast border comparison and higher levels for chunk-based fingerprinting.

## Dependencies

- Includes `<linux/types.h>` for `size_t`.
- The implementation depends on zstd internal headers and histogram helpers, but the public header intentionally keeps the dependency surface small.

## Integration Points

- Compression code can include this header to pre-split large blocks before invoking normal block compression.
- Workspace sizing and alignment requirements must be handled by the caller's compression workspace management.
- The returned split offset feeds block boundary decisions, not sequence generation directly.

## Risks

- The note says only full 128 KiB blocks are accepted for now; callers must not assume arbitrary block sizes are supported.
- `level` is constrained to 0 through 4 by implementation assertions.
- Workspace alignment is part of the ABI contract even though it is represented only as `void*`.

## Test/Build Signals

- Compile checks should ensure this lightweight header is usable in kernel code with only `<linux/types.h>`.
- API tests should validate levels 0 through 4 and correct handling of 128 KiB block inputs.
- Debug tests should intentionally exercise invalid levels, undersized workspace, and non-128 KiB blocks where assertion behavior is visible.
