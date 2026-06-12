# Research: sources/linux/rust/kernel/kunit.rs

## Purpose
This file maps Rust test assertions and test registration into Linux KUnit. It gives generated Rust documentation tests and unit tests a way to report failures through KUnit rather than unwinding or panicking like normal Rust tests.

## Important APIs/data structures
`err` and `info` print KUnit-oriented messages through `_printk` when `CONFIG_PRINTK` is set. `kunit_assert!` and `kunit_assert_eq!` are hidden macros used by generated tests. `TestResult` and `is_test_result_ok` normalize `()` and `Result<T, E>` test return types. `kunit_case` creates a `bindings::kunit_case`, and `kunit_unsafe_test_suite!` emits a static `kunit_suite` pointer in `.kunit_test_suites`. `in_kunit_test` detects whether the current task is associated with a KUnit test.

## Control flow
On assertion failure, `kunit_assert!` asks `kunit_get_current_test` for the active test. If no test exists, it prints an error sequence to the kernel log. If a test exists, it builds static KUnit location/assertion structures, calls `__kunit_do_failed_assertion`, then aborts the test through `__kunit_abort`.

## Dependencies
The file depends on KUnit bindings, `_printk`, generated `kunit_tests` macro support, `fmt::Arguments`, `CStr`, `c_str!`, and kernel prelude/error conventions.

## Integration points
Rust test generation uses these macros to create test cases and suites consumable by the C KUnit runner. `kunit_unsafe_test_suite!` is the bridge from Rust statics to the linker section scanned by KUnit.

## Risks
`__kunit_abort` terminates execution without running Rust destructors and is called through an FFI path with known unwind-like hazards. The file deliberately accepts this because KUnit failures are test-only. Static location/assertion objects must keep valid C string pointers for the full suite lifetime.

## Test/build signals
The file includes KUnit self-tests for a basic assertion and `in_kunit_test`. Build coverage requires `CONFIG_KUNIT` because `lib.rs` only exposes this module under that configuration, and `CONFIG_PRINTK` changes whether logging calls compile to `_printk`.
