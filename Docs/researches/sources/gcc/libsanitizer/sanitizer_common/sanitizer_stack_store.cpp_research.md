# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_stack_store.cpp

## Purpose
This file implements the backing storage for large numbers of stack traces. It stores traces in fixed-size blocks of `uptr`s, can pack completed blocks with delta or LZW compression, and transparently unpacks them on demand.

## Important APIs/Data Structures
Important pieces are `StackTraceHeader`, `StackStore::Store`, `Load`, `Alloc`, `Pack`, and the nested `BlockInfo` state machine. Compression helpers include `SLeb128Encoder`, `SLeb128Decoder`, `CompressDelta`, `UncompressDelta`, `CompressLzw`, `UncompressLzw`, and the `PackedHeader` format.

## Control Flow
`Store` allocates `size+1` words, writes a compact header followed by raw PCs, and tracks whether block completion may trigger future packing. `Pack` scans all blocks, and each `BlockInfo::Pack` only compresses blocks whose `stored_` counter indicates no more writes are expected; `GetOrUnpack` reverses that process lazily if a lookup touches a packed block.

## Dependencies
It depends on sanitizer atomics, mmap helpers, SLEB128 and LZW utilities, placement new, and `StackTrace`. The code is tightly coupled to the `StackStore` layout declared in `sanitizer_stack_store.h`.

## Integration Points
`sanitizer_stackdepot.cpp` is the main consumer: it persists deduplicated stack traces here and optionally drives background compression. The block-level `Allocated` accounting also feeds stack depot statistics.

## Risks
The allocation path is lock-free and intentionally wasteful around block boundaries, so incorrect `stored_` accounting would break the pack/unpack safety assumptions. Compression only pays off if at least one-eighth of a block is saved; otherwise the code flips the block to read-only unpacked state, which means compression policy directly affects memory behavior.

## Test/Build Signals
Useful signals are successful round-tripping of traces through `Store` and `Load`, plus pack/unpack preserving exact frame data. Verbose builds can also observe `Packed block` messages to validate compression thresholds and savings.
