# Research: sources/gcc/libgo/misc/cgo/testcarchive/testdata/main7.c

## Purpose
This harness checks that a high volume of calls into an archive-exported Go function does not deadlock.

## Important APIs/Data Structures
The only interesting API is `GoFunction7` from `libgo7.h`.

## Control Flow
The C `main` loops 100000 times calling `GoFunction7` and exits success if all calls return.

## Dependencies
It depends on the archive-generated export and normal C runtime linkage.

## Integration Points
This is a pure stress harness for call-frequency and scheduler/locking behavior across the archive boundary.

## Risks
Because it checks only for deadlock and not semantic output, it may miss correctness bugs while still being very good at surfacing contention or entry/exit bookkeeping problems.

## Test/Build Signals
The main signal is successful `-buildmode=c-archive` linkage followed by the expected `PASS` or error-path behavior in the companion C harness.
