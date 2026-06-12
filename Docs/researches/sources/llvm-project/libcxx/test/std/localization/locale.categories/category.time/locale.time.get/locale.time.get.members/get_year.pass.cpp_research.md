# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.time/locale.time.get/locale.time.get.members/get_year.pass.cpp

## Purpose
Validates `std::time_get<char, cpp17_input_iterator<const char*>>::get_year` parsing of one-, two-, three-, and four-digit year fields into `std::tm::tm_year`.

## Important APIs/Data Structures
- `std::time_get<char, I>` and a derived `my_facet` expose the protected constructor with a stable reference count.
- `cpp17_input_iterator<const char*>` and `base(i)` verify input iterator consumption.
- `std::ios_base::iostate`, `std::tm`, and `std::ios` carry parse status and parsed year output.

## Control Flow
- `main` repeatedly resets `err` and `std::tm`, calls `f.get_year`, and asserts both iterator position and `tm_year`.
- The cases cover two-digit pivot behavior (`68` -> 2068, `69` -> 1969), full years relative to 1900, EOF status, and a trailing non-year character preserving `goodbit`.

## Dependencies
- Depends on `<locale>`, `<ctime>`, `<ios>`, `<cassert>`, `test_iterators.h`, and `test_macros.h`.

## Integration Points
- Exercises the public `time_get::get_year` wrapper over the facet implementation used by locale parsing code.
- The iterator checks integrate with libc++ test iterator adapters rather than raw pointers only.

## Risks
- Year pivot and non-EOF status are easy to regress if parsing is delegated blindly to C library routines.
- The test assumes the standard `tm_year` offset from 1900 and exact iterator advancement for partial input.

## Test/Build Signals
- No file-local lit feature requirements or expected-failure directives are present.
- Primary compile dependencies/imports: <cassert>, <ctime>, <ios>, <locale>, "test_macros.h", "test_iterators.h".
- Runtime assertions are the sole pass/fail signal.
