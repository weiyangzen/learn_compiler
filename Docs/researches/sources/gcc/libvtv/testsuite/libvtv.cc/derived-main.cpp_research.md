# Research: sources/gcc/libvtv/testsuite/libvtv.cc/derived-main.cpp

## Purpose
This driver completes the cross-translation-unit deletion testcase. It deletes a locally defined derived object via the library helper and deletes a library-created private derived object directly through `Base*`.

## Important APIs/Data Structures
- Important symbols are the local `Derived`, `Destroy`, and `GetPrivate` declared by `lib.h`.

## Control Flow
`main` allocates a local `Derived`, hands it to `Destroy` so the virtual destructor dispatch happens in a different translation unit, then obtains a hidden derived instance via `GetPrivate()` and deletes it through `Base*` in the main TU.

## Dependencies
It depends on `lib.h`, the companion `derived-lib.cpp`, and VTV-instrumented virtual deletion.

## Integration Points
The file validates that VTV does not accidentally depend on all class knowledge being visible in one object file.

## Risks
- The case relies on an out-of-scope header and external helper definitions, so the report can only infer the full contract from usage.

## Test/Build Signals
The file carries `// { dg-do run }`, so the primary signal is successful compile and execution inside the `libvtv` testsuite with virtual-table verification instrumentation enabled.
