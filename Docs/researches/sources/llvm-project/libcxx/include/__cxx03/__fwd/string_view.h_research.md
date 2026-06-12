# Research: sources/llvm-project/libcxx/include/__cxx03/__fwd/string_view.h

## Purpose
Forward-declares `basic_string_view` and string-view aliases so dependent C++03 libc++ headers can name the type without full definitions.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `_LIBCPP_TEMPLATE_VIS`, `string_view`, `u8string_view`, `u16string_view`, `u32string_view`, `wstring_view`, `_LIBCPP_PREFERRED_NAME`. Notable configuration or feature switches include `_LIBCPP_HAS_NO_CHAR8_T`, `_LIBCPP_HAS_NO_WIDE_CHARACTERS`.

## Control Flow
There is no runtime flow. Feature gates decide which declarations and aliases are visible, then the header emits forward declarations and typedef/using aliases in namespace `std`.

## Dependencies
Direct includes: `<__cxx03/__config>`, `<__cxx03/__fwd/string.h>`.

## Integration Points
Used by adjacent libc++ headers to break include cycles and reduce dependency weight before full container, stream, string, or utility definitions are needed.

## Risks
Forward declarations must exactly match full definitions, including default template arguments and feature-gated aliases, or later inclusion can produce ODR, ABI, or ambiguity failures.

## Test/Build Signals
Compile include-order tests that include this forward header before and after the full corresponding public header.
