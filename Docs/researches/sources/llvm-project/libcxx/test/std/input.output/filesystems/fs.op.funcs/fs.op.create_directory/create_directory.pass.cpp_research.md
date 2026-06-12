# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/fs.op.funcs/fs.op.create_directory/create_directory.pass.cpp

## Purpose
This libc++ filesystem test validates single-directory creation, including existing destinations, file conflicts, symlinked destinations, and umask interaction. It exercises the standard overload set, observes error-code versus throwing behavior, and uses temporary filesystem fixtures to pin down observable semantics.

Standard synopsis cues from the file: `<filesystem>` `bool create_directory(const path& p);` `bool create_directory(const path& p, error_code& ec) noexcept;` `bool create_directory(const path& p, const path& attr);` `bool create_directory(const path& p, const path& attr, error_code& ec) noexcept;`.

## Important APIs/data structures
Important APIs/data structures include local test routines `read_umask`, `test_signatures`, `create_existing_directory`, `create_directory_one_level`, `create_directory_multi_level`, `dest_is_file`, `dest_part_is_file`, `dest_is_symlink_to_dir`, `dest_is_symlink_to_file`, `main`; type aliases or typedefs including `namespace fs`; filesystem calls `create_directory`.

## Control flow
`main` invokes the file's scenario helpers (`read_umask`, `test_signatures`, `create_existing_directory`, `create_directory_one_level`, `create_directory_multi_level`, `dest_is_file`, `dest_part_is_file`, `dest_is_symlink_to_dir`). Each helper builds a `scoped_test_env` or `static_test_env`, performs the filesystem operation through throwing and error-code overloads, then asserts path state, returned values, and error clearing.

## Dependencies
direct includes `<filesystem>`, `<type_traits>`, `<cassert>`, `"test_macros.h"`, `"filesystem_test_helper.h"`, `<sys/types.h>`, `<sys/stat.h>`; libc++ filesystem test fixtures such as `scoped_test_env`, `static_test_env`, `GetTestEC`, and file/symlink helpers; libc++ test macros for dialect, exception, wide-character, and noexcept checks; host filesystem capabilities declared by lit features such as symlink, thread, Linux, long-test, or no-filesystem gates.

## Integration points
It integrates with the libc++ `<filesystem>` conformance suite for operation functions, sharing helper fixtures with neighboring tests and validating ABI-visible overload behavior for both exception and `std::error_code` forms.

## Risks
results can vary across platforms because symlinks, device files, permissions, procfs, timestamps, and path syntax have host-specific behavior; the test must distinguish an operation returning `false`, clearing an error code, and throwing `filesystem_error` with the correct path payload.

## Test/build signals
lit directives: REQUIRES: can-create-symlinks; UNSUPPORTED: c++03, c++11, c++14; UNSUPPORTED: no-filesystem; XFAIL: using-built-library-before-llvm-12; 31 assertion-style checks in 147 source lines; passing run requires the declared filesystem features and successful cleanup of temporary test roots.
