# Research: sources/llvm-project/libc/src/__support/blockstore.h

## Purpose
This header implements `BlockStore`, a block-linked append container for support code that needs stable storage without depending on the C++ standard library containers.

## Important APIs/Data Structures
Important APIs/data structures include `LIBC_INLINE Pair get_last_blocks()`, `LIBC_INLINE Block *get_last_block()`, `LIBC_INLINE constexpr Iterator(Block *b, size_t i) : block(b), index(i)`, `LIBC_INLINE Iterator &operator++()`, `LIBC_INLINE T &operator*()`, `LIBC_INLINE Iterator operator+(int i)`, `LIBC_INLINE T *new_obj()`, `[[nodiscard]] LIBC_INLINE bool push_back(const T &value)`, `LIBC_INLINE T &back()`, `LIBC_INLINE void pop_back()`.

## Control Flow
Control flow allocates linked storage blocks on demand, constructs objects with placement new, advances iterators by block/index, erases elements, and destroys blocks through the allocator checker path.

## Dependencies
Dependencies are visible through includes: proxy/public ABI headers "hdr/stdint_proxy.h"; libc support headers "src/__support/CPP/array.h", "src/__support/CPP/new.h", "src/__support/CPP/type_traits.h", "src/__support/alloc-checker.h", "src/__support/libc_assert.h" ...; system/compiler headers <stddef.h>.

## Integration Points
Integration point is the `sources/llvm-project/libc/src/__support` support layer. Consumers include this file or depend on its CMake target to share the utility without duplicating platform or table logic.

## Risks
Risks: API contracts here are low-level and usually close to ABI, allocation, or constexpr table assumptions; type/layout changes can break downstream support code even when this file still compiles. Preprocessor branches also need coverage for the intended platform matrix.

## Test/Build Signals
Build signal is allocator support tests that construct regions, split/merge blocks, allocate object storage, iterate, erase, and destroy without violating alignment or size invariants.
