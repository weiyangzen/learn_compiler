# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formatter/format.formatter.spec/formatter.char.pass.cpp

## Purpose
This test validates standard character formatter specializations for ordinary character output.

## Important APIs/Data Structures
The tested specializations are `std::formatter<char, char>`, `std::formatter<char, wchar_t>`, and `std::formatter<wchar_t, wchar_t>`. It also checks C++23 `set_debug_format` parser-state behavior.

## Control Flow
Helpers parse either a terminating `}` or a fully consumed spec, format characters into a string, and compare the result. `test_char_type` covers representative letters and digits; C++23 code verifies debug state can be set, overwritten by parsing decimal presentation, and set again.

## Dependencies
The file includes `<format>`, `<cassert>`, `<concepts>`, `<iterator>`, `<memory>`, `<type_traits>`, plus `test_format_context.h`, `test_macros.h`, and `make_string.h`.

## Integration Points
This covers the basic character formatter surface distinct from the signedness-specific numeric presentation tests. It also checks libc++ debug formatter internals through `LIBCPP_ASSERT`.

## Risks
Cross-formatting `char` into `wchar_t` must remain enabled while unrelated character-type combinations remain disabled elsewhere. Parser state transitions for debug formatting can regress with refactors.

## Test/Build Signals
Success is runtime assertion success for all enabled character formatter specializations and constexpr debug-state checks in C++23 and newer.
