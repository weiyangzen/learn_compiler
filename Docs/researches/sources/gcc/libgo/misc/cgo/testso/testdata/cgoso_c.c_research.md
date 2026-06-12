# Research: sources/gcc/libgo/misc/cgo/testso/testdata/cgoso_c.c

## Purpose
This file is the C half of the cgo shared-object callback test. It exposes a function callable from Go and, on some platforms, a registration hook for the Go callback address.

## Important APIs/Data Structures
Key items are the global callback pointer `goCallback`, `setCallback`, `sofunc`, and the optional TLS variable `tlsvar`. Windows uses `__declspec(dllexport)` while AIX and other platforms use simpler declarations.

## Control Flow
Platform-specific preprocessor branches decide how the callback symbol is obtained. `sofunc` itself is simple: it calls `goCallback()`. The interesting setup happens in `setCallback`, which stores the function pointer when direct undefined-symbol references are not workable.

## Dependencies
It depends on platform shared-library rules, optional TLS support, and the Go side arranging callback registration when required.

## Integration Points
This file is loaded as a foreign shared object in the `testso` scenario to confirm that Go callbacks still work when they transit a C shared library boundary.

## Risks
Function-pointer callbacks across shared-library boundaries are loader- and platform-sensitive. The TLS variable also intentionally probes environments where TLS in shared objects is unsupported, so portability hazards are part of the test’s purpose.

## Test/Build Signals
Validation comes from building the shared object variant and verifying callback or exported-variable behavior from the Go side.
