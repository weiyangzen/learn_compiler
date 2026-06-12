# Research: sources/linux/tools/testing/selftests/openat2/rename_attack_test.c

## Purpose
Stress-tests `RESOLVE_BENEATH` and `RESOLVE_IN_ROOT` against a concurrent rename-exchange attack that tries to escape a dirfd-rooted path walk.

## Important APIs/Data Structures
Important functions are `setup_testdir()`, `spawn_attack()`, `flagname()`, and `test_rename_attack()`. Constants include `NUM_RENAME_TESTS` and `ROUNDS`.

## Control Flow
The test creates a temporary directory with `a/c` and `b`, opens `a`, and forks an attacker that continuously swaps `a/c` and `b` with `RENAME_EXCHANGE`. The parent repeatedly opens a long `c/../../...` path using `openat2` with each resolve mode, counts `EAGAIN`, `EXDEV`, other errors, successes, and escapes, then fails if any escape occurs.

## Dependencies
Depends on `openat2`, `renameat2`, process forking, temporary directories under `/tmp`, `prctl(PR_SET_PDEATHSIG)`, signals, and kselftest output. If `openat2` is unsupported it falls back to `openat` only to demonstrate weaker behavior.

## Integration Points
Complements the deterministic path-resolution cases in `resolve_test.c` by adding concurrent namespace mutation pressure.

## Risks
The stress loop is probabilistic and uses a fixed 400000 rounds. Timing, scheduler behavior, and filesystem semantics can influence coverage and runtime. The child is killed at the end and relies on death-signal cleanup if the parent exits early.

## Test/Build Signals
The plan has two tests, one per resolve mode. A pass prints non-escape counters and reports zero escapes; any escape count makes the case fail.
