# Research: sources/linux/include/kunit/assert.h

## Purpose
Defines KUnit assertion data structures and formatter hooks used by expectations and assertions to report precise failure details.

## Important APIs/data structures
The public surface includes structures `kunit`, `string_stream`, `kunit_assert`, `kunit_loc`, `va_format`, `kunit_fail_assert`, `kunit_unary_assert`, `kunit_ptr_not_err_assert`, `kunit_binary_assert_text`, `kunit_binary_assert`, `kunit_binary_ptr_assert`, `kunit_binary_str_assert`, `kunit_mem_assert`; enums `kunit_assert_type`; helpers `void`, `kunit_assert_prologue`, `kunit_fail_assert_format`, `kunit_unary_assert_format`, `kunit_ptr_not_err_assert_format`, `kunit_binary_assert_format`, `kunit_binary_ptr_assert_format`, `kunit_binary_str_assert_format`, `kunit_mem_assert_format`, `kunit_assert_print_msg`, `is_literal`, `is_str_literal`; macros `KUNIT_CURRENT_LOC`. The objects are KUnit-managed test scaffolding rather than production driver state.

## Control flow
Assertions are constructed by expectation/assert macros in other headers, carry source location and formatted operands through these structures, and are rendered into `string_stream` output when a KUnit check fails.

## Dependencies
Depends on `linux/err.h`, `linux/printk.h` and on core KUnit types from `kunit/test.h` or related headers. Device/OF helpers also rely on the driver core or device-tree APIs named by their includes.

## Integration points
Integrated into KUnit test suites as helper declarations for assertions, attributes, clocks, devices, device-tree overlays, and platform devices. The helpers let tests express kernel object setup while preserving automatic cleanup.

## Risks
Tests can become misleading if helper lifetimes are bypassed, assertion formatters evaluate operands incorrectly, or fake devices/clocks/overlays leak into later tests. Some helpers are only meaningful when the relevant kernel subsystem is enabled.

## Test/build signals
Build signals include KUnit-enabled compilation and matching helper definitions. Runtime signals are TAP/KUnit output, assertion failure formatting, successful resource cleanup, and absence of leaked devices, overlays, or clocks after test completion.
