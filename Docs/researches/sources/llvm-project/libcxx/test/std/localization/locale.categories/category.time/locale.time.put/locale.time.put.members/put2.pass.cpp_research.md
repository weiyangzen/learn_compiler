# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.time/locale.time.put/locale.time.put.members/put2.pass.cpp

## Purpose
Exhaustively samples the single-format-character overload of `std::time_put<char>::put` across date, time, ISO week, newline/tab, percent, and modifier cases.

## Important APIs/Data Structures
- `std::time_put<char, cpp17_output_iterator<char*>>::put(iter, ios, fill, tm*, format, modifier)`.
- `std::tm` fields including weekday, yearday, and DST; `cpp17_output_iterator`.

## Control Flow
- A fixed May 2, 2009 timestamp is formatted one directive at a time.
- Assertions cover classic outputs for `%A`, `%a`, `%B`, `%C`, `%c`, `%D`, `%F`, `%G`, `%g`, `%H`, `%I`, `%j`, `%p`, `%R`, `%r`, `%T`, `%x`, `%X`, `%Y`, `%y`, `%%`, and `E`/`O` modifiers.
- Timezone-dependent `%Z`, `%z`, and non-Windows `%+` calls are executed but their exact assertions remain commented out.

## Dependencies
- Depends on `<locale>`, `<ctime>`, `<ios>`, `<cassert>`, `test_iterators.h`, and `test_macros.h`.

## Integration Points
- Provides broad conformance coverage for the formatter layer beneath stream time output.

## Risks
- Several directives depend on C library `strftime` behavior; unsupported `%+` on Windows is explicitly avoided.

## Test/Build Signals
- No file-local lit feature requirements or expected-failure directives are present.
- Primary compile dependencies/imports: <cassert>, <ctime>, <ios>, <locale>, "test_macros.h", "test_iterators.h".
- Runtime assertions are exact except for known timezone-dependent directives.
