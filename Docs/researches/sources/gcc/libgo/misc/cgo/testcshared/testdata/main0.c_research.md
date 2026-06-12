# Research: sources/gcc/libgo/misc/cgo/testcshared/testdata/main0.c

## Purpose
This is the baseline `-buildmode=c-shared` executable harness for a directly linked libgo shared library.

## Important APIs/Data Structures
It calls `DidInitRun`, `DidMainRun`, `FromPkg`, and `Divu` from the generated headers `p.h` and `libgo.h`.

## Control Flow
The program checks that shared-library init ran, shared-library main did not, that `FromPkg` returns `1024`, and that `Divu(2264, 31)` returns `73`, then prints `PASS`.

## Dependencies
It depends on successful shared-library linking and correct export visibility for the tested Go functions.

## Integration Points
This is the direct-link analogue of the c-archive baseline harness.

## Risks
It checks only a small export surface, so it is strong on startup and symbol visibility but narrow on broader runtime behavior.

## Test/Build Signals
The main signal is successful `-buildmode=c-shared` loading or symbol lookup plus the expected `PASS`/stderr checks in the C driver.
