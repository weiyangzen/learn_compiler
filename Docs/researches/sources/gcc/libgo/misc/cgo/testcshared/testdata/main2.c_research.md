# Research: sources/gcc/libgo/misc/cgo/testcshared/testdata/main2.c

## Purpose
This harness checks startup side effects of a c-shared library that does not export ordinary functions.

## Important APIs/Data Structures
The key item is file descriptor `30`, which the shared library is expected to open and write into before `main` reads from it.

## Control Flow
The program repeatedly tries to read from fd `30`, tolerating `EBADF`/`EINVAL` while waiting for a background thread in the shared library to initialize it, then prints the received string once data arrives.

## Dependencies
It depends on the shared library performing side-effectful initialization in another thread and on Unix file-descriptor semantics.

## Integration Points
This validates that c-shared startup code can do useful work even without explicit function calls from the C host.

## Risks
The polling loop is intentionally tolerant but can still be timing-sensitive or flaky under slow startup conditions. Because it relies on a hard-coded fd number, the library side must coordinate carefully.

## Test/Build Signals
The main signal is successful `-buildmode=c-shared` loading or symbol lookup plus the expected `PASS`/stderr checks in the C driver.
