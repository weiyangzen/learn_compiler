# Research: sources/llvm-project/libcxx/test/support/filesystem_test_helper.h

## Purpose
Builds cross-platform filesystem test environments and helpers for creating files, directories, symlinks, hard links, fifos, sockets, error codes, and expected exception diagnostics.

## Important APIs/data structures
Namespace `utils` wraps platform filesystem primitives such as `mkdir`, `symlink`, `link`, `setenv`, `unsetenv`, `space`, `fopen64`, `ftruncate64`, `getcwd`, and `exists`. `scoped_test_env` creates and removes a unique temporary root and offers path sanitization plus creation helpers. `static_test_env` builds a standard directory tree with files, symlinks, and iteration lists. `CWDGuard` restores cwd. `GetTestEC`, `ErrorIs`, `SleepFor`, `NormalizeExpectedPerms`, `ExceptionChecker`, and `GetWindowsInaccessibleDir` support assertions.

## Control flow
`scoped_test_env` chooses a unique temp directory from cwd hash, creates it, canonicalizes it, and removes it recursively in the destructor after making contents writable. Creation helpers sanitize paths under the root and assert system-call success.

## Dependencies
Uses `<filesystem>`, platform POSIX or Windows headers, standard error and chrono utilities, `assert_macros.h`, `make_string.h`, `test_macros.h`, and `format_string.h`.

## Integration points
Included by `std::filesystem` tests to share fixtures and platform normalization.

## Risks
Uses `std::system` for mkdir, chmod, rmdir, and rm; path sanitization rejects `..` but still assumes test-controlled inputs. Socket creation may use `tmpnam` on some non-Android platforms for long paths.

## Test/build signals
Assertions and aborts expose failed setup, unsupported platform features, wrong error codes, mismatched exception paths, and unexpected filesystem error text.
