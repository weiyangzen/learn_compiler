# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.modifiers/string_insert/size_pointer_size.pass.cpp

## Purpose

This libc++ conformance test covers `basic_string::insert(size_type pos, const charT* s, size_type n)`, the positional pointer overload with an explicit character count. It verifies that exactly `n` characters are inserted, including zero-count insertions, valid insertions at many destination positions, out-of-range handling for invalid destination positions, self-insertion from `data()`, allocator variants, ASan annotation correctness, and C++20 constexpr support.

Unlike the null-terminated pointer overload, this API is count-based and can insert a prefix of the supplied character sequence without reading to a terminator.

## Important APIs/Data Structures

- `S::insert(size_type, const value_type*, size_type)` is the overload under test.
- Template parameter `S` lets the same test run for `std::string`, `min_allocator` strings, and `safe_allocator` strings.
- `S::size_type` and `S::value_type` keep the helper generic.
- `std::out_of_range` is expected only when the destination position is invalid (`pos > old_size`).
- `LIBCPP_ASSERT(s.__invariants())` and `is_string_asan_correct(s)` check implementation invariants and sanitizer metadata after successful insertion.

## Control Flow

The helper `test` records the original size and string value. For valid positions, it calls `s.insert(pos, str, n)`, then checks invariants, expected contents, and ASan correctness. For invalid positions in exception-enabled runtime execution, it expects `std::out_of_range` and verifies that the string still equals the saved copy.

The main template `test<S>` contains a large case table. It inserts prefixes of length 0, 1, 2, 4, 5, 9, 10, 19, and 20 from source literals of lengths 0, 5, 10, and 20 into destination strings of sizes 0, 5, 10, and 20. Destination positions include beginning, interior offsets, near-end offsets, end, and one-past-end invalid positions.

After the table, the self-insertion block inserts `s_short.data(), s_short.size()` into the same string repeatedly and inserts a long string's own data into itself once. This specifically tests aliasing when the pointer source overlaps the destination storage.

## Dependencies

- Standard headers: `<string>`, `<stdexcept>`, and `<cassert>`.
- libc++ test support: `test_macros.h`, `min_allocator.h`, and `asan_testing.h`.
- `data()` is used as a source pointer in the self-insertion cases; in C++20 constexpr mode, the static assertions instantiate only the standard string and `min_allocator` variants in this file.

## Integration Points

The file integrates with the broader string insertion suite as the count-aware companion to `size_pointer.pass.cpp`. It exercises implementation paths that copy raw character ranges into string storage and therefore intersects with capacity growth, SSO transitions, allocator behavior, and contiguous-container sanitizer annotations.

The self-insertion cases are important integration points for internal mutation algorithms: implementations that read from the source pointer after reallocation or movement can corrupt results.

## Risks

- Count-based insertion must not overread based on null termination; the expected strings depend on exactly `n` characters being copied.
- The invalid-position tests require that `out_of_range` be thrown before mutating the destination.
- Self-insertion can expose aliasing bugs, especially when repeated short-string insertions cross from small-string storage to heap storage.
- The large table is repetitive, so expected-output mistakes are the main maintenance risk.
- ASan annotation checks may fail even when string contents are correct if the implementation forgets to update container annotations after growth.

## Test/Build Signals

- Runtime builds pass only if all `assert`, `LIBCPP_ASSERT`, and ASan checks succeed.
- Exception-enabled runtime builds must catch `std::out_of_range` for one-past-end positions and preserve the original string.
- C++11 and later runtime builds include `min_allocator` and `safe_allocator`.
- C++20 and later compile-time checks require `static_assert(test<std::string>())` and `static_assert(test<basic_string<..., min_allocator>>())` to compile.
