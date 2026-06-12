# Research: sources/gcc/libgo/misc/cgo/testcshared/testdata/main1.c

## Purpose
This harness validates a c-shared library through `dlopen`/`dlsym` rather than direct linkage.

## Important APIs/Data Structures
The helper functions `check_int8` and `check_int32` load named exports and validate their return values. `main` opens the supplied shared library and probes `DidInitRun`, `DidMainRun`, and `FromPkg`.

## Control Flow
The program dynamically opens the library, resolves each required symbol, calls it, checks the returned value, and aborts with descriptive errors on missing symbols or wrong results before printing `PASS`.

## Dependencies
It depends on `<dlfcn.h>` and a shared object exposing the expected symbols with C-callable names.

## Integration Points
This isolates dynamic-loader behavior from direct-link behavior in the c-shared test suite.

## Risks
The harness assumes the named symbols use a stable exported ABI. Any loader-path or visibility issue turns into a hard `dlsym` failure.

## Test/Build Signals
The main signal is successful `-buildmode=c-shared` loading or symbol lookup plus the expected `PASS`/stderr checks in the C driver.
