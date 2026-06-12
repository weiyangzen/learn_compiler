# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formatter/format.context/format.context/locale.pass.cpp

## Purpose
This test validates `basic_format_context::locale()` for contexts constructed with explicit locales.

## Important APIs/Data Structures
The tested APIs are `std::basic_format_context<OutIt, CharT>::locale()`, `test_format_context_create`, `std::locale`, and runtime argument access through `context.arg`.

## Control Flow
For each enabled character type, the test constructs contexts with `en_US.UTF-8` and `fr_FR.UTF-8`. It verifies stored arguments, performs an output write, and asserts that `locale()` returns the selected locale and not the other one.

## Dependencies
It includes `<format>`, `<iterator>`, `<cassert>`, `make_string.h`, `platform_support.h`, `test_basic_format_arg.h`, `test_format_context.h`, and `test_macros.h`. It requires localization and the two named locales.

## Integration Points
Locale-aware format overloads pass locale state through `basic_format_context` to formatter specializations. This test isolates retrieval rather than formatting semantics.

## Risks
Locale availability and platform locale naming are external test-environment dependencies. Context construction must store or reference locale state correctly without disturbing arguments or output.

## Test/Build Signals
Success is runtime assertion success in locale-enabled configurations. Incorrect locale propagation appears as equality/inequality assertion failure.
