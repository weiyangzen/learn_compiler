# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/fs.op.funcs/fs.op.create_hard_link/create_hard_link.pass.cpp

## Purpose
This libc++ filesystem test validates hard-link creation for files and failure cases such as directories or nonexistent sources. It exercises the standard overload set, observes error-code versus throwing behavior, and uses temporary filesystem fixtures to pin down observable semantics.

Standard synopsis cues from the file: `<filesystem>` `void create_hard_link(const path& existing_symlink, const path& new_symlink);` `void create_hard_link(const path& existing_symlink, const path& new_symlink,` `error_code& ec) noexcept;`.

## Important APIs/data structures
Important APIs/data structures include local test routines `test_signatures`, `test_error_reporting`, `create_file_hard_link`, `create_directory_hard_link_fails`, `main`; type aliases or typedefs including `namespace fs`; filesystem calls `create_hard_link`.

## Control flow
`main` invokes the file's scenario helpers (`test_signatures`, `test_error_reporting`, `create_file_hard_link`, `create_directory_hard_link_fails`, `main`). Each helper builds a `scoped_test_env` or `static_test_env`, performs the filesystem operation through throwing and error-code overloads, then asserts path state, returned values, and error clearing.

## Dependencies
direct includes `<filesystem>`, `"test_macros.h"`, `"filesystem_test_helper.h"`; libc++ filesystem test fixtures such as `scoped_test_env`, `static_test_env`, `GetTestEC`, and file/symlink helpers; libc++ test macros for dialect, exception, wide-character, and noexcept checks; host filesystem capabilities declared by lit features such as symlink, thread, Linux, long-test, or no-filesystem gates.

## Integration points
It integrates with the libc++ `<filesystem>` conformance suite for operation functions, sharing helper fixtures with neighboring tests and validating ABI-visible overload behavior for both exception and `std::error_code` forms.

## Risks
results can vary across platforms because symlinks, device files, permissions, procfs, timestamps, and path syntax have host-specific behavior; the test must distinguish an operation returning `false`, clearing an error code, and throwing `filesystem_error` with the correct path payload.

## Test/build signals
lit directives: REQUIRES: can-create-symlinks; UNSUPPORTED: c++03, c++11, c++14; UNSUPPORTED: no-filesystem; XFAIL: LIBCXX-ANDROID-FIXME && !android-device-api={{21|22|23}}; 9 assertion-style checks in 83 source lines; passing run requires the declared filesystem features and successful cleanup of temporary test roots.
