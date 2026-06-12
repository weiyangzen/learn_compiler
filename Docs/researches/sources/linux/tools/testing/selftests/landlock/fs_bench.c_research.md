# Research: sources/linux/tools/testing/selftests/landlock/fs_bench.c

## Purpose

This program benchmarks the runtime cost of expensive Landlock filesystem access checks. It builds a deep nested directory tree, optionally installs one Landlock rule per directory, repeatedly attempts a denied file creation at the deepest level, and reports user/system CPU clocks for the benchmark interval.

## Important APIs/Data Structures

- `usage()` prints command-line help for `-h`, `-L`, `-d`, and `-n`.
- `build_directory()` creates the directory chain, optionally builds and enforces a Landlock ruleset, and returns an `O_PATH` FD for the deepest directory.
- `remove_recursively()` removes the generated nested directories after benchmarking.
- Landlock APIs include `landlock_create_ruleset()`, `landlock_add_rule()`, and `landlock_restrict_self()`.
- The benchmark uses `struct landlock_ruleset_attr` with handled access rights `LANDLOCK_ACCESS_FS_IOCTL_DEV`, `LANDLOCK_ACCESS_FS_WRITE_FILE`, and `LANDLOCK_ACCESS_FS_MAKE_REG`.
- Each directory rule is a `struct landlock_path_beneath_attr` allowing only `LANDLOCK_ACCESS_FS_IOCTL_DEV`.
- Timing uses `times()` and `struct tms`.

## Control Flow

`main()` parses options, defaults to 10,000 nested directories and 100,000 iterations with Landlock enabled, prints the benchmark configuration, records start CPU times, and calls `build_directory()`.

`build_directory()` optionally checks that the Landlock ABI is at least 7, creates a ruleset for write/create/ioctl-device checks, opens the current directory with `O_PATH`, and loops over the requested depth. For each directory level, it optionally adds a rule for the current directory, creates child directory `d`, opens it, and closes the previous FD. After the tree is built, it sets `PR_SET_NO_NEW_PRIVS` and enforces the ruleset when Landlock is enabled.

The benchmark loop repeatedly calls `openat(curr, "file.txt", O_CREAT | O_TRUNC | O_WRONLY, 0600)`. With Landlock enabled, success is considered an error and `EACCES` is expected; without Landlock, successful opens are closed to provide a baseline. After timing ends, the program prints system and user clock deltas, closes the deepest FD, and removes the generated tree from deepest to root.

## Dependencies

The benchmark depends on Linux Landlock UAPI headers, local syscall wrappers from `wrappers.h`, `prctl`, directory FD operations, `mkdirat`, `openat`, `unlinkat`, and POSIX process timing. It assumes the current working directory is writable and can hold the requested depth of nested `d` directories.

## Integration Points

The Landlock Makefile adds this program to `TEST_GEN_PROGS`, but it is a benchmark rather than a pass/fail conformance test. It integrates with Landlock performance investigations by making path-walk access checks scale with directory depth and rule count, which helps expose kernel-side performance changes.

## Risks

The cleanup logic assumes all generated directories are named `d` and that no unrelated directory tree with that shape should remain in the current working directory. Very large depths can hit filesystem path, inode, file descriptor, or time limits. The benchmark measures more than pure Landlock cost because directory creation, open failures, and filesystem behavior contribute to total CPU clocks. In the Landlock-enabled open loop, the code checks `fd == 0` instead of `fd >= 0`, which still catches one success case but would not flag a positive-FD success as an explicit benchmark error before closing it.

## Test/Build Signals

Successful output includes the configuration banner, benchmark conclusion, system and user clock counts, and clocks per second. Failures call `err()` or `errx()` for low Landlock ABI, syscall errors, unexpected allowed access, or cleanup failures. Build requires the local Landlock wrappers and kernel headers; runtime requires a Landlock ABI of 7 or newer unless `-L` disables Landlock.
