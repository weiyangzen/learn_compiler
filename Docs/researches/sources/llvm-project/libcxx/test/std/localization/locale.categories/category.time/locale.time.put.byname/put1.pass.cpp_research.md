# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.time/locale.time.put.byname/put1.pass.cpp

## Purpose
Exercises `std::time_put_byname<char>` formatting in named English, French, and Japanese UTF-8 locales.

## Important APIs/Data Structures
- Derived `my_facet` from `std::time_put_byname<char, cpp17_output_iterator<char*>>`.
- `time_put::put` pattern overload with `%A`, `%a`, `%u`, and `%Ou` directives.
- `platform_support.h` locale macros for portable locale names.

## Control Flow
- A fixed `std::tm` for Saturday, May 2, 2009 is formatted against three locale facets.
- Each block builds an output string from the iterator range and asserts exact localized output, with alternative accepted spellings for French and platform-specific Japanese alternate digits.

## Dependencies
- Depends on `<locale>`, `<ctime>`, `<ios>`, `<cassert>`, `test_iterators.h`, `test_macros.h`, and `platform_support.h`.

## Integration Points
- Connects C++ locale facets to platform LC_TIME data and libc++ iterator adapter behavior.

## Risks
- Locale database spelling, casing, alternate digit availability, and OS-specific locale support can make expectations platform-sensitive.

## Test/Build Signals
- Lit/build directives in the file: XFAIL: netbsd; XFAIL: LIBCXX-FREEBSD-FIXME; REQUIRES: locale.en_US.UTF-8; REQUIRES: locale.fr_FR.UTF-8; REQUIRES: locale.ja_JP.UTF-8.
- Primary compile dependencies/imports: <cassert>, <ctime>, <ios>, <locale>, "test_macros.h", "test_iterators.h", "platform_support.h" // locale name macros.
- `REQUIRES` gates named locale availability; runtime assertions validate output.
