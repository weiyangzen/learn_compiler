# Research: sources/llvm-project/libc/test/src/stdio/scanf_core/parser_test.cpp

## Purpose
This file tests `scanf_core::Parser` by comparing parsed format sections against expected `FormatSection` values. It covers raw text, ordinary conversions, flags, widths, length modifiers, scansets, multiple arguments, and optional positional index mode.

## Important APIs/data structures
The central type is `LIBC_NAMESPACE::scanf_core::Parser<ArgList>`, which returns `scanf_core::FormatSection` records. Important fields under test include `raw_string`, `has_conv`, `flags`, `max_width`, `length_modifier`, `output_ptr`, `conv_name`, and `scan_set`. Helper functions `init` and `evaluate` wrap varargs into `LIBC_NAMESPACE::internal::ArgList`. Comparisons use `ASSERT_SFORMAT_EQ` and `EXPECT_SFORMAT_EQ`.

## Control flow
`evaluate` constructs a parser for a format string and vararg list, repeatedly calls `get_next_section()`, and copies nonempty sections into an output array. Individual tests then build expected sections and compare them to the parser output. Scanset tests build `bitset<256>` instances for literals, ranges, inverted sets, hyphen placement, right bracket handling, and backward ranges. Index-mode tests are compiled only when `LIBC_COPT_SCANF_DISABLE_INDEX_MODE` is not defined.

## Dependencies
The test includes LLVM libc bit helpers, `bitset`, `string_view`, `arg_list`, and `scanf_core/parser.h`. It also uses standard `<stdarg.h>` and the custom scanf matcher support from `test/UnitTest/ScanfMatcher.h`.

## Integration points
This is the parser contract test for downstream `scanf_core::convert` and public scanf-family functions. It verifies that vararg pointers are selected correctly, including positional references such as `%3$d`, and that assignment suppression leaves `output_ptr` unset.

## Risks
The helper loop stops when `raw_string` is empty, so a malformed parser termination condition could affect how many sections are observed. Index-mode coverage is conditional, which means builds disabling that feature intentionally lose positional parsing checks.

## Test/build signals
The CMake target is `parser_test` in the `libc_stdio_unittests` suite. Passing indicates that format strings are decomposed into the expected low-level sections and that optional positional argument handling matches the configured build.
