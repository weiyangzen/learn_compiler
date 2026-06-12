# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/output.streams/ostream.formatted/ostream.formatted.print/locale-specific_form.pass.cpp

## Purpose

This large C++23-and-later test validates locale-specific formatting for ostream `std::print`, `std::println`, `vprint_unicode`, and `vprint_nonunicode` behavior.

## Important APIs and Data Structures

Important local data structures include custom `std::numpunct<char>` facets that use `#` as the decimal separator and `_` grouping, plus a Unicode numpunct facet when Unicode support is enabled. Helper overloads named `test` compare formatted output from stream overloads under the global locale, an explicitly supplied locale, and unicode/nonunicode print paths. Scenario helpers cover bool, integer, floating-point formats, and blank-line println.

## Control Flow

`main` runs bool, integer, and floating-point test groups for `float`, `double`, and `long double`, then checks blank-line println behavior. The helper groups vary global locale, stream locale, explicit locale arguments, presentation type, precision, alternate form, grouping, sign, fill, alignment, and zero padding.

## Dependencies

It depends on `<ostream>`, `<cassert>`, `test_macros.h`, `make_string.h`, `platform_support.h`, `test_format_string.h`, `assert_macros.h`, and `concat_macros.h`. Lit requires `locale.en_US.UTF-8` and disables unsupported pre-C++23, no-localization, no-filesystem, and known availability configurations.

## Integration Points

The file integrates C++ formatting, locale facets, iostream output, libc++ platform locale names, Unicode conditionals, and the ostream print API family.

## Risks

Risks include accidentally using the wrong locale source, grouping signs or digits incorrectly, applying locale-specific form to non-`L` formats, mishandling Unicode decimal/group separators, or producing different padding widths after localization.

## Test/Build Signals

A passing run provides high-value runtime signal for locale-specific print formatting across booleans, integers, floating-point formats, explicit locales, global locale changes, and println blank-line behavior.
