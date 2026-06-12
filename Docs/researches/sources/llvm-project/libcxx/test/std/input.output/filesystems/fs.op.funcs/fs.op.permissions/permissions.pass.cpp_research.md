# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/fs.op.funcs/fs.op.permissions/permissions.pass.cpp

## Purpose
This libc++ filesystem test validates permission replacement, addition, removal, symlink handling, and error reporting. It exercises the standard overload set, observes error-code versus throwing behavior, and uses temporary filesystem fixtures to pin down observable semantics.

Standard synopsis cues from the file: `<filesystem>` `void permissions(const path& p, perms prms,` `perm_options opts = perm_options::replace);` `void permissions(const path& p, perms prms, std::error_code& ec) noexcept;` `void permissions(const path& p, perms prms, perm_options opts, std::error_code);`.

## Important APIs/data structures
Important APIs/data structures include local test routines `test_signatures`, `test_error_reporting`, `basic_permissions_test`, `TestCase`, `test_no_resolve_symlink_on_symlink`, `main`; helper data structures `TestCase`; type aliases or typedefs including `namespace fs`, `PR = fs::perms`; filesystem calls `permissions`.

## Control flow
`main` invokes the file's scenario helpers (`test_signatures`, `test_error_reporting`, `basic_permissions_test`, `TestCase`, `test_no_resolve_symlink_on_symlink`, `main`). Each helper builds a `scoped_test_env` or `static_test_env`, performs the filesystem operation through throwing and error-code overloads, then asserts path state, returned values, and error clearing.

## Dependencies
direct includes `<filesystem>`, `"test_macros.h"`, `"filesystem_test_helper.h"`; libc++ filesystem test fixtures such as `scoped_test_env`, `static_test_env`, `GetTestEC`, and file/symlink helpers; libc++ test macros for dialect, exception, wide-character, and noexcept checks; host filesystem capabilities declared by lit features such as symlink, thread, Linux, long-test, or no-filesystem gates.

## Integration points
It integrates with the libc++ `<filesystem>` conformance suite for operation functions, sharing helper fixtures with neighboring tests and validating ABI-visible overload behavior for both exception and `std::error_code` forms.

## Risks
results can vary across platforms because symlinks, device files, permissions, procfs, timestamps, and path syntax have host-specific behavior; the test must distinguish an operation returning `false`, clearing an error code, and throwing `filesystem_error` with the correct path payload.

## Test/build signals
lit directives: REQUIRES: can-create-symlinks; UNSUPPORTED: c++03, c++11, c++14; UNSUPPORTED: no-filesystem; XFAIL: LIBCXX-ANDROID-FIXME && target={{i686|x86_64}}-{{.+}}-android{{.*}}; XFAIL: LIBCXX-ANDROID-FIXME && android-device-api={{21|22}}; 19 assertion-style checks in 199 source lines; passing run requires the declared filesystem features and successful cleanup of temporary test roots.
