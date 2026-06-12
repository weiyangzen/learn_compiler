# Research: sources/linux/tools/testing/selftests/openat2/resolve_test.c

## Purpose
Validates `openat2(2)` path-resolution constraints for `RESOLVE_BENEATH`, `RESOLVE_IN_ROOT`, `RESOLVE_NO_XDEV`, `RESOLVE_NO_MAGICLINKS`, and `RESOLVE_NO_SYMLINKS`.

## Important APIs/Data Structures
Defines `struct basic_test` and `NUM_OPENAT2_OPATH_TESTS`. Important functions are `setup_testdir()` and `test_openat2_opath_tests()`. Each case includes a dir, path, `struct open_how`, expected success or errno, and expected resulting path.

## Control Flow
The setup unshares the mount namespace, makes `/tmp` private, creates a root tree with symlinks, proc magic-link references, a tmpfs mount, and tricky `..` paths. The test loops over 88 cases, auto-adds `O_PATH` except for creation cases, opens the requested dirfd, invokes `sys_openat2()`, and compares either the negative errno or final fd target.

## Dependencies
Requires root because it unshares and mounts tmpfs. Depends on `/proc`, `/tmp`, mount namespaces, symlink behavior, helper wrappers, and kselftest.

## Integration Points
This is the main semantic resolver test for openat2 and shares helper logic with ABI and attack tests.

## Risks
The whole test is skipped for non-root users. Path comparisons depend on procfs fd symlinks and the isolated mount setup. Mount namespace failures abort via kselftest helper macros.

## Test/Build Signals
The kselftest plan is 88 cases. Unsupported openat2 skips cases; non-root execution exits skip with `all tests require euid == 0`.
