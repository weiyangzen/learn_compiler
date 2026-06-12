# Research: sources/linux/lib/kunit/assert_test.c

## Purpose
This file is a KUnit self-test suite for assertion formatting helpers in `assert.c`.

## Important APIs and Data Structures
- The suite name is `kunit-assert`.
- Test cases cover `is_literal()`, `is_str_literal()`, `kunit_assert_prologue()`, `kunit_assert_print_msg()`, all major assertion formatters, `kunit_assert_hexdump()`, and memory assertion formatting.
- Helper macros check substring presence or absence in formatted string-stream output.
- `get_str_from_stream()` extracts stream contents and registers cleanup with `kunit_add_action()`.

## Control Flow
Each test allocates one or more KUnit string streams, invokes a formatter or helper with constructed assertion data, extracts the resulting string, and verifies expected substrings. Pointer tests build architecture-neutral expected address strings with `%px`. Hexdump tests compare buffers with known differing bytes and ensure mismatch markers appear only when expected.

## Dependencies
The file depends on `<kunit/test.h>`, the internal `string-stream` API, and visible KUnit-only symbols from `assert.c`.

## Integration Points
The file is compiled as `assert_test.o` only for built-in `CONFIG_KUNIT_TEST=y` according to the KUnit Makefile. It validates formatting behavior used by all KUnit assertion macros.

## Risks
Substring-based validation can miss ordering or exact-whitespace regressions. Pointer output expectations depend on `%px` behavior and buffer sizing. The tests exercise formatting logic but not the macro expansion paths that create every assertion structure in normal tests.

## Test/Build Signals
Successful execution of the `kunit-assert` suite is the primary signal. Build inclusion requires `CONFIG_KUNIT_TEST=y`, not merely modular KUnit self-tests.
