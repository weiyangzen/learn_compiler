# Research: sources/linux/tools/testing/selftests/mount/Makefile

## Purpose
This Makefile builds and registers the mount selftests for unprivileged remount behavior and `nosymfollow` behavior.

## Important APIs/Data Structures
- Sets `CFLAGS = -Wall -O2`.
- `TEST_PROGS` registers `run_unprivileged_remount.sh` and `run_nosymfollow.sh`.
- `TEST_GEN_FILES` declares generated binaries `unprivileged-remount-test` and `nosymfollow-test`.
- Includes `../lib.mk`.

## Control Flow
- The kselftest build compiles the two C binaries.
- The kselftest runner invokes the shell wrappers, not the binaries directly.

## Dependencies
- Depends on standard C compiler tooling and common kselftest `lib.mk`.
- Runtime dependencies are user namespaces, mount namespaces, and filesystem mount permissions.

## Integration Points
- Connects the two mount C tests to kselftest through shell wrappers that can perform skip checks.

## Risks
- If wrappers are bypassed, some skip handling may not occur.
- Both generated binaries operate on `/tmp`, so concurrent mount namespace tests must stay isolated.

## Test/Build Signals
- Successful build produces `unprivileged-remount-test` and `nosymfollow-test`.
- Kselftest execution reports wrapper pass/fail/skip status.
