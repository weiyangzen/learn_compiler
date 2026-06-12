# Research: sources/gcc/libgo/misc/cgo/testcshared/testdata/go2c2go/m1/c.c

## Purpose
This file is the C middle-hop in a Go-to-C-to-Go shared-library test.

## Important APIs/Data Structures
Its sole API is `CFunc`, which calls `GoFunc` from the generated header and combines the result into a new integer `(GoFunc() << 8) + 2`.

## Control Flow
The control flow is a single nested call from C back into Go, deliberately simple so the test isolates cross-language reentry.

## Dependencies
It depends on `libtestgo2c2go.h` and the shared-library export `GoFunc`.

## Integration Points
This sits in the `go2c2go` test scenario where Go calls into C and C calls back into Go through the shared library surface.

## Risks
Even trivial reentry tests are sensitive to initialization and symbol-resolution bugs, which is exactly why this file stays minimal.

## Test/Build Signals
The main signal is successful `-buildmode=c-shared` loading or symbol lookup plus the expected `PASS`/stderr checks in the C driver.
