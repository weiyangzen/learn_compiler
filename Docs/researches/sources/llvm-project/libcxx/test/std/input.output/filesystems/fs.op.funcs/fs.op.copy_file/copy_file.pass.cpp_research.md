# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/fs.op.funcs/fs.op.copy_file/copy_file.pass.cpp

## Purpose
This libc++ filesystem test validates regular-file copy semantics, copy-option conflict handling, overwrite/update/skip behavior, and attribute preservation. It exercises the standard overload set, observes error-code versus throwing behavior, and uses temporary filesystem fixtures to pin down observable semantics.

Standard synopsis cues from the file: `<filesystem>` `bool copy_file(const path& from, const path& to);` `bool copy_file(const path& from, const path& to, error_code& ec) noexcept;` `bool copy_file(const path& from, const path& to, copy_options options);` `bool copy_file(const path& from, const path& to, copy_options options, error_code& ec) noexcept;`.

## Important APIs/data structures
Important APIs/data structures include local test routines `test_signatures`, `test_error_reporting`, `non_regular_file_test`, `test_attributes_get_copied`, `copy_dir_test`, `copy_file`, `main`; type aliases or typedefs including `namespace fs`, `CO = fs::copy_options`, `Sec = std::chrono::seconds`; filesystem calls `copy_file`.

## Control flow
`main` invokes the file's scenario helpers (`test_signatures`, `test_error_reporting`, `non_regular_file_test`, `test_attributes_get_copied`, `copy_dir_test`, `copy_file`, `main`). Each helper builds a `scoped_test_env` or `static_test_env`, performs the filesystem operation through throwing and error-code overloads, then asserts path state, returned values, and error clearing.

## Dependencies
direct includes `<filesystem>`, `<type_traits>`, `<chrono>`, `<cassert>`, `"assert_macros.h"`, `"test_macros.h"`, `"filesystem_test_helper.h"`; libc++ filesystem test fixtures such as `scoped_test_env`, `static_test_env`, `GetTestEC`, and file/symlink helpers; libc++ test macros for dialect, exception, wide-character, and noexcept checks; host filesystem capabilities declared by lit features such as symlink, thread, Linux, long-test, or no-filesystem gates.

## Integration points
It integrates with the libc++ `<filesystem>` conformance suite for operation functions, sharing helper fixtures with neighboring tests and validating ABI-visible overload behavior for both exception and `std::error_code` forms.

## Risks
results can vary across platforms because symlinks, device files, permissions, procfs, timestamps, and path syntax have host-specific behavior; the test must distinguish an operation returning `false`, clearing an error code, and throwing `filesystem_error` with the correct path payload.

## Test/build signals
lit directives: UNSUPPORTED: c++03, c++11, c++14; UNSUPPORTED: no-filesystem; XFAIL: using-built-library-before-llvm-13; XFAIL: LIBCXX-ANDROID-FIXME && !android-device-api={{21|22|23}}; 43 assertion-style checks in 202 source lines; passing run requires the declared filesystem features and successful cleanup of temporary test roots.
