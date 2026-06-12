# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_allocator.h

## Purpose
Declares shared sanitizer allocator interfaces and includes the allocator implementation building blocks used by sanitizer runtimes.

## Important APIs/Data Structures
Declares allocator name globals, `AllocatorMayReturnNull`, `SetAllocatorMayReturnNull`, `IsAllocatorOutOfMemory`, `SetAllocatorOutOfMemory`, `PrintHintAllocatorCannotReturnNull`, `ForEachChunkCallback`, template `RandomShuffle`, `NoOpMapUnmapCallback`, RSS-limit APIs, and includes size-class, stats, primary, local-cache, secondary, and combined allocator headers.

## Control Flow
`RandomShuffle` performs in-place Fisher-Yates style shuffling using sanitizer random state. `NoOpMapUnmapCallback` methods intentionally do nothing. Most APIs are declarations implemented elsewhere.

## Dependencies
Depends on sanitizer common types, flat map, internal definitions, lock-free stack, libc helpers, list, address-space view, mutex, process maps, type traits, and allocator component headers.

## Integration Points
Included by sanitizer allocator implementation files and runtime allocators that compose primary/secondary allocators. `sanitizer_allocator_combined.h` requires being included through this header.

## Risks
This header is broad and pulls in many allocator components; include-order and macro assumptions matter. `RandomShuffle` mutates caller-provided random state and array. Global allocator behavior flags are process-wide.

## Test/Build Signals
Any sanitizer runtime using allocator components validates this header at build time. Allocator unit tests validate shuffle only indirectly unless dedicated tests exist.

