# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_stack_store.h

## Purpose
This header defines the `StackStore` abstraction used to store huge numbers of stack traces compactly. It provides the public contract and block geometry used by the implementation in `sanitizer_stack_store.cpp`.

## Important APIs/Data Structures
`StackStore` exposes `Store`, `Load`, `Allocated`, `Pack`, `LockAll`, `UnlockAll`, and `TestOnlyUnmap`. The nested `BlockInfo` class encapsulates one fixed-size block and tracks `data_`, `stored_`, a spin mutex, and a `State` enum with `Storing`, `Packed`, and `Unpacked`.

## Control Flow
Callers store traces and receive a 32-bit `Id`, which is later translated back through `IdToOffset` and `OffsetToId`. Packing and locking operate block-by-block, and the header makes clear that packed blocks unpack permanently after the first read.

## Dependencies
It depends on sanitizer atomics, common runtime types, mutexes, and `StackTrace`. The design also assumes the block-count and block-size constants multiply to the full `u32` id space.

## Integration Points
The stack depot uses this header as its storage backend, and fork-handling paths use `LockAll`/`UnlockAll` to keep the structure stable across `fork()`. Compression settings from higher layers map directly onto `StackStore::Compression`.

## Risks
The ID scheme deliberately lets `UINT32_MAX + 1` wrap to `0`, with the comment that this only occurs when the store is exhausted; users must treat `0` as empty. The state machine and block locking are subtle enough that concurrent readers/writers depend heavily on the implementation respecting the declared semantics.

## Test/Build Signals
Compile-time `static_assert` validates id-space coverage. Runtime tests should cover id round-tripping, full-block transitions, compression modes, and fork-related locking behavior.
