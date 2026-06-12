# Research: sources/llvm-project/libc/src/__support/block.h

## Purpose
This header implements an allocator block metadata model for carving, splitting, merging, and validating memory regions with alignment constraints.

## Important APIs/Data Structures
Important APIs/data structures include `LIBC_INLINE constexpr size_t align_down(size_t value, size_t alignment)`, `LIBC_INLINE constexpr size_t align_up(size_t value, size_t alignment)`, `LIBC_INLINE static Block *from_usable_space(void *usable_space)`, `LIBC_INLINE static const Block *from_usable_space(const void *usable_space)`, `LIBC_INLINE size_t outer_size() const`, `LIBC_INLINE static size_t outer_size(size_t inner_size)`, `LIBC_INLINE size_t inner_size() const`, `LIBC_INLINE static size_t inner_size(size_t outer_size)`, `LIBC_INLINE size_t inner_size_free() const`, `LIBC_INLINE static size_t inner_size_free(size_t outer_size)`.

## Control Flow
Control flow interprets a byte span as allocator blocks, computes aligned usable regions, marks blocks used/free, and updates neighboring metadata when splitting or merging.

## Dependencies
Dependencies are visible through includes: proxy/public ABI headers "hdr/stdint_proxy.h"; libc support headers "src/__support/CPP/algorithm.h", "src/__support/CPP/cstddef.h", "src/__support/CPP/limits.h", "src/__support/CPP/new.h", "src/__support/CPP/optional.h" ....

## Integration Points
Integration point is the `sources/llvm-project/libc/src/__support` support layer. Consumers include this file or depend on its CMake target to share the utility without duplicating platform or table logic.

## Risks
Risks: API contracts here are low-level and usually close to ABI, allocation, or constexpr table assumptions; type/layout changes can break downstream support code even when this file still compiles. Preprocessor branches also need coverage for the intended platform matrix.

## Test/Build Signals
Build signal is allocator support tests that construct regions, split/merge blocks, allocate object storage, iterate, erase, and destroy without violating alignment or size invariants.
