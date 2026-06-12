# Research: sources/linux/lib/kunit/assert.c

## Purpose
This file formats KUnit expectation and assertion failures into string streams. It centralizes the human-readable failure text for unary, pointer, binary, string, and memory comparison assertions.

## Important APIs and Data Structures
- `kunit_assert_prologue()` writes failure type and source location.
- `kunit_assert_print_msg()` appends optional user messages.
- Formatters include `kunit_fail_assert_format()`, `kunit_unary_assert_format()`, `kunit_ptr_not_err_assert_format()`, `kunit_binary_assert_format()`, `kunit_binary_ptr_assert_format()`, `kunit_binary_str_assert_format()`, and `kunit_mem_assert_format()`.
- Test-visible helpers include `is_literal()`, `is_str_literal()`, and `kunit_assert_hexdump()`.
- The file formats into `struct string_stream` and consumes assertion structures from `<kunit/assert.h>`.

## Control Flow
Each formatter casts the base `struct kunit_assert` to the specific assertion type with `container_of()`, writes a standard expectation line, conditionally prints evaluated values when the original expression text was not already a literal, and appends user messages. Memory assertions handle null operands specially, otherwise print paired hexdumps marking differing bytes.

## Dependencies
The file depends on KUnit assertion and test headers, visibility annotations, pointer error helpers, slab allocation for literal comparison, and the internal `string-stream` API.

## Integration Points
KUnit assertion macros build assertion structures and call these formatters when expectations or assertions fail. `assert_test.c` directly tests the visible helper and formatting functions.

## Risks
Formatting code runs on failure paths but still allocates in `is_literal()`, so allocation failure can suppress literal detection and cause extra value output. Pointer formatting uses `%px`, which is useful for tests but must respect kernel pointer-printing policy. The string-literal heuristic is simple and only recognizes quoted text matching the runtime value.

## Test/Build Signals
`assert_test.c` provides KUnit coverage for prologue text, optional messages, literal detection, pointer formatting, string formatting, hexdumps, and memory assertions. The file is included in `kunit-objs` when KUnit is enabled.
