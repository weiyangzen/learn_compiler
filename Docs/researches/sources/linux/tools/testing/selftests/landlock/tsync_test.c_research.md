# Research: sources/linux/tools/testing/selftests/landlock/tsync_test.c

## Purpose
Tests `LANDLOCK_RESTRICT_SELF_TSYNC`, ensuring Landlock restrictions and `no_new_privs` synchronize correctly across threads, competing callers, interruptions, and special flag combinations.

## Important APIs/Data Structures
Uses pthreads, `prctl(PR_SET_NO_NEW_PRIVS)`, `landlock_restrict_self(..., LANDLOCK_RESTRICT_SELF_TSYNC)`, a shared ruleset from `create_ruleset()`, cleanup handlers, and signal stress helpers.

## Control Flow
Single-thread and multi-thread tests enforce a ruleset with TSYNC. Other tests create diverging domains, run concurrent TSYNC calls, and spawn 200 idle threads plus a signaler to exercise interrupted TSYNC kernel paths. The fixture `tsync_without_ruleset` passes `-1` as ruleset fd with combinations of TSYNC and logging flags and verifies expected errno or success.

## Dependencies
Depends on `common.h`, Landlock UAPI, pthreads, signals, and kernel TSYNC support.

## Integration Points
Part of Landlock selftests for process-credential synchronization and newer restrict-self logging flags.

## Risks
The interruption test is timing-sensitive and intentionally high-thread-count. Behavior depends on restart semantics and exact flag validation in the kernel.

## Test/Build Signals
Requires pthread linkage in the selftest build. Passing signals include successful TSYNC returns, no-new-privs observed in canceled threads, and expected `EBADF` for invalid ruleset combinations.
