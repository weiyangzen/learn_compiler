# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.modifiers/string_insert/size_string.pass.cpp

## Purpose

This libc++ conformance test covers `basic_string::insert(size_type pos1, const basic_string& str)`, the positional overload that inserts another string object. It verifies correct insertion at valid positions, `std::out_of_range` behavior for invalid destination positions, allocator variants, ASan annotation correctness, C++20 constexpr support, and an LWG 2946 overload-resolution case involving braced string construction.

The data matrix inserts empty, 5-character, 10-character, and 20-character source strings into destination strings of sizes 0, 5, 10, and 20.

## Important APIs/Data Structures

- `S::insert(size_type, const S&)` is the overload under test.
- Template parameter `S` covers `std::string` and custom allocator string specializations.
- `S::size_type` represents the destination insertion position.
- `std::out_of_range` is expected when `pos > old_size`.
- `LIBCPP_ASSERT(s.__invariants())` and `is_string_asan_correct(s)` verify internal and sanitizer-visible consistency.
- The LWG 2946 block uses `s.insert(0, {"abc", 1})` to ensure overload resolution inserts a one-character string rather than treating the braced initializer incorrectly.

## Control Flow

The helper `test` snapshots the original string, checks whether `pos` is valid, and either performs insertion plus invariant/content/ASan checks or expects an `out_of_range` exception with no mutation.

`test_string` enumerates positions for empty, 5-character, 10-character, and 20-character destination strings. Valid positions include beginning, representative middle positions, near-end positions, and end; invalid positions are one past the end.

The top-level `test` runs `test_string` for `std::string` and, in C++11 and later, `min_allocator` and `safe_allocator` string variants. It then executes the LWG 2946 regression check in C++11 and later. `main` runs the suite and adds `static_assert(test())` in C++20 and later.

## Dependencies

- Standard headers: `<string>`, `<stdexcept>`, and `<cassert>`.
- libc++ test support: `test_macros.h`, `min_allocator.h`, and `asan_testing.h`.
- The LWG 2946 regression depends on C++11 braced initialization being available.

## Integration Points

This file covers the direct string-to-string insertion overload in the same directory as pointer, pointer-count, repeated-character, iterator, and string-view-like insertion tests. It is a baseline for overload selection because many other overloads can accept similar-looking arguments.

ASan validation makes the test relevant to libc++'s storage annotation implementation, and the custom allocator variants integrate with allocator-specific string behavior.

## Risks

- Overload resolution is a notable risk because braced arguments and view-like arguments can select unintended overloads; the LWG 2946 check guards one known issue.
- Invalid-position tests require exception safety: the destination must be unchanged after `out_of_range`.
- Insertions of larger source strings can cross SSO/capacity boundaries and reveal allocation, copying, or annotation defects.
- The test does not explicitly cover inserting a string into itself for this overload; self-aliasing is covered by pointer-oriented sibling tests instead.

## Test/Build Signals

- Runtime success requires all content assertions, internal invariant checks, and ASan checks to pass.
- Exception-enabled runtime builds must throw `std::out_of_range` when the destination position is greater than the original size.
- C++11 and later builds include allocator variants and the LWG 2946 regression block.
- C++20 and later builds require `static_assert(test())`, proving the covered operations are constexpr-compatible.
