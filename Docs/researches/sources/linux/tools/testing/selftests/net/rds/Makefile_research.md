# Research: sources/linux/tools/testing/selftests/net/rds/Makefile

## Purpose

This Makefile registers the RDS selftest runner and support files with kselftest and generates a small build-location include file used by installed tests.

## Important APIs/Data Structures

- The `all` rule writes `include.sh` containing `mk_build_dir=<current directory>`.
- `TEST_PROGS := run.sh` registers the main runner.
- `TEST_FILES` includes `include.sh`, `settings`, and `test.py`.
- `EXTRA_CLEAN` removes generated `include.sh` and `/tmp/rds_logs`.

## Control Flow

The only custom build step emits `include.sh`. `../../lib.mk` then handles kselftest build, install, and clean behavior.

## Dependencies

It depends on `../../lib.mk` and the local RDS scripts. The generated include is consumed by `run.sh`.

## Integration Points

`include.sh` lets `run.sh` find the original build directory even when tests are installed somewhere else. `TEST_FILES` ensures Python and settings support are present in the installed test package.

## Risks

If `include.sh` is stale or not generated, installed tests may look for kernel source and object paths relative to the wrong directory. Cleaning `/tmp/rds_logs` is broad but scoped to this test's documented log default.

## Test/Build Signals

Successful `make` creates `include.sh`. Kselftest should expose `run.sh` as the executable program and copy the support files.
