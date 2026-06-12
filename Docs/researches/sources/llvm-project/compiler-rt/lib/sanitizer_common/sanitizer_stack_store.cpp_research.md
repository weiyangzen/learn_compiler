# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_stack_store.cpp

## Purpose
Implements stack trace storage, block allocation, and compression for the sanitizer stack depot.

## Important APIs/Data Structures
- `StackTraceHeader` packs trace size and tag into one `uptr` preceding stored PCs.
- `SLeb128Encoder`/`SLeb128Decoder` delta-encode pointer streams.
- `PackedHeader` stores compressed block size and compression type.
- `BlockInfo::GetOrUnpack` and `BlockInfo::Pack` manage packed/unpacked block transitions.

## Control Flow
`Store` allocates contiguous slots for header plus PCs, writes them, and marks block progress. Allocation uses atomic bumping of `total_frames_`; if a requested trace would cross a block boundary, it marks the tail/head as stored and retries. `Pack` scans completed storing blocks, compresses into a temporary block, keeps packed data only if it saves at least one eighth of a block, makes it read-only, and unmaps the original. `Load` resolves the ID to a block and unpacks on demand.

## Dependencies
Depends on sanitizer mmap/mprotect, atomics, SLEB128 helpers, LZW helpers, stacktrace definitions, and internal memory copying.

## Integration Points
Called from `StackDepotNode::store/load`; compression work can be triggered by the stack depot background thread.

## Risks
Cross-block allocation retry logic is subtle. Compression must round sizes to page boundaries before unmapping. Blocks are mprotected read-only, so any accidental writes after packing/unpacking can fault. Corrupt packed headers or mismatched compression types hit `CHECK`/`UNREACHABLE`.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Compression tests should compare loaded traces before/after `Delta` and `LZW` packing, including full-block and low-savings cases.
