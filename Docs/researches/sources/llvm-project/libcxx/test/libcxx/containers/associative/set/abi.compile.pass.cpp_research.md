# Research: sources/llvm-project/libcxx/test/libcxx/containers/associative/set/abi.compile.pass.cpp

## Purpose
Pins `std::set` ABI layout and alignment for allocator storage, compressed-pair padding, and over-aligned comparators.

## Important APIs/Data Structures
Defines small-pointer allocators, final allocators, `common_base_allocator`, `set_alloc`, and `user_struct`; uses `AlignedLess` for comparator alignment checks.

## Control Flow
Static assertions branch on 64-bit and 32-bit `size_t`, with GCC-specific expected `user_struct` sizes, and check container sizes/alignments for several allocators and element types.

## Dependencies
Includes `<cstdint>`, `<set>`, allocator test helpers, and `test_macros.h`; unsupported with `libcpp-abi-no-compressed-pair-padding`.

## Integration Points
Covers the object-layout contract for ordered set containers under libc++ ABI settings.

## Risks
Any allocator representation, compiler attribute, or ABI macro change can intentionally break the assertions. The test is compile-only.

## Test/Build Signals
Signal is the set of `sizeof` and `TEST_ALIGNOF` static assertions.
