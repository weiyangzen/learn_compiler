# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/fs.op.funcs/fs.op.copy/copy.pass.cpp

## Purpose
This libc++ filesystem test validates the multi-mode `std::filesystem::copy` dispatcher for files, directories, symlinks, and special-file error paths. It exercises the standard overload set, observes error-code versus throwing behavior, and uses temporary filesystem fixtures to pin down observable semantics.

Standard synopsis cues from the file: `<filesystem>` `void copy(const path& from, const path& to);` `void copy(const path& from, const path& to, error_code& ec);` `void copy(const path& from, const path& to, copy_options options);` `void copy(const path& from, const path& to, copy_options options,`.

## Important APIs/data structures
Important APIs/data structures include local test routines `signature_test`, `test_error_reporting`, `from_is_symlink`, `from_is_regular_file`, `from_is_directory`, `test_copy_symlinks_to_symlink_dir`, `test_dir_create_symlink`, `test_otherwise_no_effects_clause`, `main`; helper data structures `FileInfo`; type aliases or typedefs including `namespace fs`, `CO = fs::copy_options`; filesystem calls `copy`.

## Control flow
`main` invokes the file's scenario helpers (`signature_test`, `test_error_reporting`, `from_is_symlink`, `from_is_regular_file`, `from_is_directory`, `test_copy_symlinks_to_symlink_dir`, `test_dir_create_symlink`, `test_otherwise_no_effects_clause`). Each helper builds a `scoped_test_env` or `static_test_env`, performs the filesystem operation through throwing and error-code overloads, then asserts path state, returned values, and error clearing.

## Dependencies
direct includes `<filesystem>`, `<type_traits>`, `<cstddef>`, `<cassert>`, `"test_macros.h"`, `"filesystem_test_helper.h"`; libc++ filesystem test fixtures such as `scoped_test_env`, `static_test_env`, `GetTestEC`, and file/symlink helpers; libc++ test macros for dialect, exception, wide-character, and noexcept checks; host filesystem capabilities declared by lit features such as symlink, thread, Linux, long-test, or no-filesystem gates.

## Integration points
It integrates with the libc++ `<filesystem>` conformance suite for operation functions, sharing helper fixtures with neighboring tests and validating ABI-visible overload behavior for both exception and `std::error_code` forms.

## Risks
results can vary across platforms because symlinks, device files, permissions, procfs, timestamps, and path syntax have host-specific behavior; the test must distinguish an operation returning `false`, clearing an error code, and throwing `filesystem_error` with the correct path payload.

## Test/build signals
lit directives: REQUIRES: can-create-symlinks; UNSUPPORTED: c++03, c++11, c++14; UNSUPPORTED: no-filesystem; XFAIL: LIBCXX-ANDROID-FIXME && !android-device-api={{21|22|23}}; 71 assertion-style checks in 333 source lines; passing run requires the declared filesystem features and successful cleanup of temporary test roots.
