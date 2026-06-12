# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_stack_store.h

## Purpose
Declares `StackStore`, a block-based storage engine for many stack traces with optional compression.

## Important APIs/Data Structures
- `StackStore::Id` is a 32-bit nonzero handle to stored trace data.
- `Compression` supports `None`, `Delta`, and `LZW`.
- Blocks are `kBlockSizeFrames` frames, with `kBlockCount` blocks covering the ID space.
- Nested `BlockInfo` tracks block pointer, stored-frame count, mutex, and state: storing, packed, or unpacked.

## Control Flow
Clients call `Store` with a `StackTrace`, receive an ID, then later call `Load`. `Pack` tries to compress completed blocks; `Load` transparently unpacks a packed block. `LockAll`/`UnlockAll` support fork safety.

## Dependencies
Depends on sanitizer atomics, mmap helpers, mutexes, stacktrace definitions, and compression implementation in the `.cpp` file.

## Integration Points
`sanitizer_stackdepot.cpp` uses `StackStore` as backing storage for deduplicated stack IDs.

## Risks
ID zero is reserved for empty stack, and `UINT32_MAX` wraps to zero when offset is incremented. The fixed block geometry is memory-large and relies on lazy mmap. Block state transitions are concurrency-sensitive.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. StackDepot tests should cover storing/loading tags, boundary IDs, packing/unpacking, fork locking, and test-only unmap paths.
