# Research: sources/linux/tools/testing/selftests/fchmodat2/fchmodat2_test.c

## Purpose
Validates `fchmodat2` behavior for regular files and symlinks, especially `AT_SYMLINK_NOFOLLOW`.

## Important APIs/Data Structures
`syscall(__NR_fchmodat2)`, `mkdtemp`, `openat`, `symlinkat`, `fstatat(AT_SYMLINK_NOFOLLOW)`, `unlinkat`, and kselftest helpers.

## Control Flow
Each test creates a temp directory with `regfile` and `symlink`. `test_regfile` chmods the file with no flags and with `AT_SYMLINK_NOFOLLOW`, checking modes. `test_symlink` chmods through the symlink to affect the target, then tries nofollow chmod on the symlink itself; if the filesystem rejects symlink chmod it skips, otherwise it validates the symlink mode changed and target did not.

## Dependencies
Requires `fchmodat2` syscall, writable `/tmp`, symlink support, and filesystem behavior that may or may not support symlink mode changes.

## Integration Points
Syscall ABI selftest for chmod semantics and glibc-independent direct syscall use.

## Risks
Cleanup bug paths call `unlink(dirname)` for a directory in one error branch, but normal cleanup uses `rmdir`. Symlink chmod support is filesystem-specific and intentionally skip-tolerant.

## Test/Build Signals
Two kselftest result lines: `fchmodat2(regfile)` and `fchmodat2(symlink)` with pass/fail/skip.
