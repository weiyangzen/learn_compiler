# Research: sources/llvm-project/libcxx/test/std/input.output/string.streams/helper_types.h

## Purpose
This helper header defines sentinel and conversion types used by string stream overload-resolution tests. It distinguishes const-only string-view conversion, non-const-only conversion, unrelated object types, non-openmode sentinels, and non-allocator sentinels.

## Important APIs/Data Structures
- `ConstConvertibleStringView` converts to `std::basic_string_view` only for const objects.
- `NonConstConvertibleStringView` converts only for non-const objects.
- `SomeObject`, `NonMode`, and `NonAllocator` provide negative overload-resolution inputs.
- `static_assert` checks pin the intended conversion behavior.

## Control Flow
- The header declares helper types and immediately verifies their conversion properties.
- Including tests pass these types to constructors and `str` members to check constrained overload participation.
- No runtime work occurs in the header itself.

## Dependencies
- Uses `<string_view>` and `<concepts>`.
- Uses `test_macros.h` for wide-character guards.
- Direct includes in this file: `<string_view>`, `<concepts>`, `"test_macros.h"`.

## Integration Points
- Supports C++26 string-view-like overload tests for `basic_stringbuf`, `basic_istringstream`, and `basic_ostringstream`.
- Keeps negative overload tests independent from ad hoc local helper classes.

## Risks
- Incorrect conversion operators would make SFINAE checks test the wrong condition.
- Feature guards must stay aligned with the rest of the libc++ string stream tests.

## Test/Build Signals
- 16 runtime assert checks, 16 static assertion checks
- Directive gates: none recorded in the source.
- Passing means successful compile and, for `.pass.cpp`, normal execution with all assertions satisfied.
