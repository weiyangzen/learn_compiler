# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/fs.op.funcs/fs.op.hard_lk_ct/hard_link_count.pass.cpp

## Purpose
This libc++ filesystem test validates `std::filesystem::hard_lk_ct` conformance. It exercises the standard overload set, observes error-code versus throwing behavior, and uses temporary filesystem fixtures to pin down observable semantics.

Standard synopsis cues from the file: `<filesystem>` `uintmax_t hard_link_count(const path& p);` `uintmax_t hard_link_count(const path& p, std::error_code& ec) noexcept;`.

## Important APIs/data structures
Important APIs/data structures include local test routines `signature_test`, `hard_link_count_for_file`, `hard_link_count_for_directory`, `hard_link_count_increments_test`, `hard_link_count_error_cases`, `main`; type aliases or typedefs including `namespace fs`.

## Control flow
`main` invokes the file's scenario helpers (`signature_test`, `hard_link_count_for_file`, `hard_link_count_for_directory`, `hard_link_count_increments_test`, `hard_link_count_error_cases`, `main`). Each helper builds a `scoped_test_env` or `static_test_env`, performs the filesystem operation through throwing and error-code overloads, then asserts path state, returned values, and error clearing.

## Dependencies
direct includes `<filesystem>`, `<type_traits>`, `<cassert>`, `"test_macros.h"`, `"filesystem_test_helper.h"`; libc++ filesystem test fixtures such as `scoped_test_env`, `static_test_env`, `GetTestEC`, and file/symlink helpers; libc++ test macros for dialect, exception, wide-character, and noexcept checks; host filesystem capabilities declared by lit features such as symlink, thread, Linux, long-test, or no-filesystem gates.

## Integration points
It integrates with the libc++ `<filesystem>` conformance suite for operation functions, sharing helper fixtures with neighboring tests and validating ABI-visible overload behavior for both exception and `std::error_code` forms.

## Risks
results can vary across platforms because symlinks, device files, permissions, procfs, timestamps, and path syntax have host-specific behavior; the test must distinguish an operation returning `false`, clearing an error code, and throwing `filesystem_error` with the correct path payload.

## Test/build signals
lit directives: REQUIRES: can-create-symlinks; UNSUPPORTED: c++03, c++11, c++14; UNSUPPORTED: no-filesystem; XFAIL: LIBCXX-ANDROID-FIXME && !android-device-api={{21|22|23}}; 14 assertion-style checks in 113 source lines; passing run requires the declared filesystem features and successful cleanup of temporary test roots.
