# Research: sources/llvm-project/libcxx/test/libcxx/algorithms/alg.modifying.operations/copy_move_trivial.pass.cpp

## Purpose
This C++20 libc++ test checks the positive side of contiguous transfer optimization: `std::copy`, `std::move`, `copy_backward`, `move_backward`, `copy_n`, and ranges equivalents should forward to `memmove` when the source and destination types make that optimization valid.

## Important APIs/Data Structures
The file defines a global `memmove_called` flag and a templated `__builtin_memmove` overload that sets the flag before calling the real void-pointer builtin. Test data covers `Foo`, ordinary integral types, signedness conversions, `bool` to `char`, raw pointers, function pointers, member pointers, bitfield-containing structs, and over-aligned structs. `test_one`, `test_copy_and_move`, `test_all_permutations_from_to_sent`, and `test_different_signedness` generate the algorithm matrix.

## Control Flow
`main` calls `test`. `test` runs built-in, user-defined, conversion, pointer, function/member pointer, bitfield, alignment, and signedness scenarios. Each scenario asserts `memmove_called` is false before the algorithm, true afterward, then validates destination values.

## Dependencies
The test uses `<algorithm>`, `<ranges>`, `<iterator>`, `<limits>`, `<type_traits>`, `<cstdint>`, and `test_iterators.h`. Lit excludes pre-C++20, GCC, and modules because the test replaces a compiler builtin.

## Integration Points
It covers libc++'s optimized contiguous copy/move implementation and its ability to unwrap raw and test contiguous iterators while respecting value-preserving transfer rules.

## Risks
The test is sensitive to compiler builtin overload behavior. It also assumes libc++ optimization remains observable through `__builtin_memmove`.

## Test/Build Signals
A passing run means every tested trivial transfer route hits the optimized memmove path and still produces assignment-compatible results.
