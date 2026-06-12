# Research: sources/gcc/libgo/misc/cgo/testcarchive/testdata/main8.c

## Purpose
This harness tests preemption/termination behavior for an archive-exported Go function.

## Important APIs/Data Structures
The only imported API is `GoFunction8` from `libgo8.h`, followed by a fallback `abort()` if control returns.

## Control Flow
The C program calls `GoFunction8` and expects that function to terminate the program before returning. If execution reaches the next line, `abort()` makes the failure unmistakable.

## Dependencies
It depends on archive-generated Go code implementing the expected exit path.

## Integration Points
This is a direct harness for the c-archive preemption/termination regression being exercised by `GoFunction8`.

## Risks
The test is binary: either the process exits as expected or it aborts. That is good for detection but gives little diagnostic detail by itself.

## Test/Build Signals
The main signal is successful `-buildmode=c-archive` linkage followed by the expected `PASS` or error-path behavior in the companion C harness.
