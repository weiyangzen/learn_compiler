# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/fs.op.funcs/fs.op.remove_all/toctou.pass.cpp

## Purpose
This libc++ filesystem test validates recursive removal counts and behavior for nested directories, symlinks, and missing roots. It exercises the standard overload set, observes error-code versus throwing behavior, and uses temporary filesystem fixtures to pin down observable semantics.

Standard synopsis cues from the file: `<filesystem>` `Test for a time-of-check to time-of-use issue with std::filesystem::remove_all.` `Scenario:` `The attacker wants to get directory contents deleted, to which he does not have access.` `He has a way to get a privileged binary call `std::filesystem::remove_all()` on a`.

## Important APIs/data structures
Important APIs/data structures include local test routines `main`; filesystem calls `remove_all`, `exists`, `create_directory`, `remove`, `create_directory_symlink`.

## Control flow
`main` invokes the file's scenario helpers (`main`). Each helper builds a `scoped_test_env` or `static_test_env`, performs the filesystem operation through throwing and error-code overloads, then asserts path state, returned values, and error clearing.

## Dependencies
direct includes `<cstdio>`, `<filesystem>`, `<system_error>`, `<thread>`, `"filesystem_test_helper.h"`; libc++ filesystem test fixtures such as `scoped_test_env`, `static_test_env`, `GetTestEC`, and file/symlink helpers; host filesystem capabilities declared by lit features such as symlink, thread, Linux, long-test, or no-filesystem gates.

## Integration points
It integrates with the libc++ `<filesystem>` conformance suite for operation functions, sharing helper fixtures with neighboring tests and validating ABI-visible overload behavior for both exception and `std::error_code` forms.

## Risks
results can vary across platforms because symlinks, device files, permissions, procfs, timestamps, and path syntax have host-specific behavior; the test must distinguish an operation returning `false`, clearing an error code, and throwing `filesystem_error` with the correct path payload.

## Test/build signals
lit directives: UNSUPPORTED: c++03, c++11, c++14; UNSUPPORTED: no-localization; UNSUPPORTED: no-threads; UNSUPPORTED: no-filesystem; UNSUPPORTED: using-built-library-before-llvm-14; XFAIL: target={{.+}}-windows-{{.+}}; compile/config coverage across 89 source lines; passing run requires the declared filesystem features and successful cleanup of temporary test roots.
