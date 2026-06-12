# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/fs.op.funcs/fs.op.equivalent/equivalent.pass.cpp

## Purpose
This libc++ filesystem test validates identity comparison for filesystem entries, including hard links, special files, and missing-path diagnostics. It exercises the standard overload set, observes error-code versus throwing behavior, and uses temporary filesystem fixtures to pin down observable semantics.

Standard synopsis cues from the file: `<filesystem>` `bool equivalent(path const& lhs, path const& rhs);` `bool equivalent(path const& lhs, path const& rhs, std::error_code& ec) noexcept;`.

## Important APIs/data structures
Important APIs/data structures include local test routines `signature_test`, `equivalent_test`, `equivalent_reports_error_if_input_dne`, `equivalent_hardlink_succeeds`, `equivalent_is_other_succeeds`, `main`; helper data structures `TestCase`; type aliases or typedefs including `namespace fs`.

## Control flow
`main` invokes the file's scenario helpers (`signature_test`, `equivalent_test`, `equivalent_reports_error_if_input_dne`, `equivalent_hardlink_succeeds`, `equivalent_is_other_succeeds`, `main`). Each helper builds a `scoped_test_env` or `static_test_env`, performs the filesystem operation through throwing and error-code overloads, then asserts path state, returned values, and error clearing.

## Dependencies
direct includes `<filesystem>`, `<type_traits>`, `<cassert>`, `"assert_macros.h"`, `"test_macros.h"`, `"filesystem_test_helper.h"`; libc++ filesystem test fixtures such as `scoped_test_env`, `static_test_env`, `GetTestEC`, and file/symlink helpers; libc++ test macros for dialect, exception, wide-character, and noexcept checks; host filesystem capabilities declared by lit features such as symlink, thread, Linux, long-test, or no-filesystem gates.

## Integration points
It integrates with the libc++ `<filesystem>` conformance suite for operation functions, sharing helper fixtures with neighboring tests and validating ABI-visible overload behavior for both exception and `std::error_code` forms.

## Risks
results can vary across platforms because symlinks, device files, permissions, procfs, timestamps, and path syntax have host-specific behavior; the test must distinguish an operation returning `false`, clearing an error code, and throwing `filesystem_error` with the correct path payload.

## Test/build signals
lit directives: REQUIRES: can-create-symlinks; UNSUPPORTED: c++03, c++11, c++14; UNSUPPORTED: no-filesystem; XFAIL: LIBCXX-ANDROID-FIXME && !android-device-api={{21|22|23}}; 21 assertion-style checks in 129 source lines; passing run requires the declared filesystem features and successful cleanup of temporary test roots.
