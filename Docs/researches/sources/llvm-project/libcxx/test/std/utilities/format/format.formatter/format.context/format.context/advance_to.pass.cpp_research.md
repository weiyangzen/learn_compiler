# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formatter/format.context/format.context/advance_to.pass.cpp

## Purpose
This test validates `basic_format_context::advance_to(iterator)`, ensuring the context's output iterator can be redirected.

## Important APIs/Data Structures
The key type is `std::basic_format_context<OutIt, CharT>`. The test uses `cpp20_output_iterator` wrapping string iterators and creates contexts through `test_format_context_create`.

## Control Flow
For each enabled character type, the test creates three one-character strings, writes through `context.out()`, advances to the next string's iterator twice, and verifies each write landed in the expected string.

## Dependencies
The file includes `<format>`, `<cassert>`, `<string>`, `test_macros.h`, `test_format_context.h`, and `test_iterators.h`.

## Integration Points
Formatters use `advance_to` when they write through local iterator copies and need to update the context's current output position. It is part of the formatter/context contract.

## Risks
Move-only or proxy output iterators can expose incorrect storage of the iterator inside the context. Failing to update the internal iterator causes subsequent formatter writes to go to stale output.

## Test/Build Signals
Success is runtime assertion success across supported character types including optional `wchar_t` and `char8_t`.
