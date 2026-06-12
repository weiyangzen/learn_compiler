# Research: sources/llvm-project/libc/test/src/stdio/scanf_core/converter_test.cpp

## Purpose
This unit test exercises low-level scanf conversion behavior before it reaches public `scanf` wrappers. It verifies raw literal matching, whitespace handling, `%s`, `%c`, and scanset `%[` conversion behavior against a `StringReader`.

## Important APIs/data structures
The key APIs are `scanf_core::raw_match` and `scanf_core::convert`. The tests build `scanf_core::FormatSection` values directly, including `has_conv`, `conv_name`, `flags`, `max_width`, `output_ptr`, and `scan_set`. Input is driven through `scanf_core::StringReader`, and scansets use `LIBC_NAMESPACE::cpp::bitset<256>`.

## Control flow
`RawMatchBasic` and `RawMatchSpaces` advance a string reader through literal and whitespace format fragments, checking `READ_OK` or `MATCHING_FAILURE` and exact `chars_read()` positions. The conversion tests then configure a `FormatSection` and call `convert` repeatedly, checking output buffers and reader advancement for string, no-write string, width-limited string, character, and scanset conversions.

## Dependencies
The file depends on LLVM libc C++ `string_view`, scanf core converter/core structs/string reader headers, and the unit test framework.

## Integration points
The tests validate the contract that the higher-level scanf parser and public scanf functions rely on: format sections must drive reader consumption, assignment suppression, max width, null termination for strings, and scanset membership consistently.

## Risks
This file directly constructs `FormatSection`, so it can pass even if parser-to-converter wiring is wrong. It focuses on string-like conversions and does not cover numeric conversion here.

## Test/build signals
The tests are built as `converter_test` by the scanf core CMake file when file support gating permits it. Passing gives focused signal on converter state transitions and reader positions.
