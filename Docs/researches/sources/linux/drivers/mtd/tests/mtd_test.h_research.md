# Research: sources/linux/drivers/mtd/tests/mtd_test.h

## Purpose
This header declares shared MTD test helpers and provides a small cooperative-abort helper for long-running test loops.

## Important APIs/data structures
`mtdtest_relax()` calls `cond_resched()` and returns `-EINTR` if the current task has a pending signal. The header declares erase, bad-block scan, good-block erase, read, and write helper functions implemented in `mtd_test.c`.

## Control flow
Test modules include this header, periodically call `mtdtest_relax()` inside loops, and call the declared helper functions for common MTD operations. A pending signal lets destructive or long tests abort cleanly.

## Dependencies
The header depends on `linux/mtd/mtd.h` for `struct mtd_info` and `linux/sched/signal.h` for signal checks.

## Integration points
It is the shared contract between individual MTD test modules and `mtd_test.c`. It keeps helper signatures consistent across all tests built by the tests Makefile.

## Risks
Callers must propagate `mtdtest_relax()` failures to make aborts effective. The header contains no include guard, relying on simple inclusion patterns in this directory.

## Test/build signals
Build failures would show mismatched helper prototypes or missing MTD types. Runtime signal handling is visible as `aborting test due to pending signal!` and `-EINTR` propagation from module initialization.
