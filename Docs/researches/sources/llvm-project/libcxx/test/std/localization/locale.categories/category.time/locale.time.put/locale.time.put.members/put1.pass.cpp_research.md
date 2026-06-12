# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.time/locale.time.put/locale.time.put.members/put1.pass.cpp

## Purpose
Checks the pattern-range overload of `std::time_put<char>::put` for ordinary and alternative month formatting.

## Important APIs/Data Structures
- `std::time_put<char, cpp17_output_iterator<char*>>` through a derived facet.
- `put(iter, ios, fill, tm*, pattern, pat_end)` and `cpp17_output_iterator`.

## Control Flow
- Formats a fixed `std::tm` with full weekday/abbreviated weekday pattern and then `%Om`.
- Converts the output iterator range into `std::string` and asserts exact classic-locale text.

## Dependencies
- Depends on `<locale>`, `<ctime>`, `<ios>`, `<cassert>`, `test_iterators.h`, and `test_macros.h`.

## Integration Points
- Covers public `time_put` pattern parsing and formatter dispatch in the classic locale.

## Risks
- Pattern scanning or alternate modifier handling can regress independently of single-format overloads.

## Test/Build Signals
- No file-local lit feature requirements or expected-failure directives are present.
- Primary compile dependencies/imports: <cassert>, <ctime>, <ios>, <locale>, "test_macros.h", "test_iterators.h".
- Runtime assertions compare exact formatted strings.
