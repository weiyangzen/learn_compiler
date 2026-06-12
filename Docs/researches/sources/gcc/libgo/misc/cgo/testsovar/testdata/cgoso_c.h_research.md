# Research: sources/gcc/libgo/misc/cgo/testsovar/testdata/cgoso_c.h

## Purpose
This header declares an exported C variable in a way that works across Windows DLL and non-Windows shared-object builds.

## Important APIs/Data Structures
The key item is `exported_var`, with the `VAR` macro selecting `__declspec(dllexport)`, `__declspec(dllimport)`, or `extern` depending on platform and build mode.

## Control Flow
All branching is preprocessor-based. The selected declaration changes based on `WIN32`, `EXPORT_DLL`, and `IMPORT_DLL`.

## Dependencies
It depends on the matching `cgoso_c.c` definition and on the test build setting the correct preprocessor symbols for import/export mode.

## Integration Points
It forms the ABI contract for the testsovar cgo regression that checks importing C variables from shared libraries.

## Risks
Import/export annotations are platform-sensitive and easy to get wrong. A mismatch between declaration mode and how the library is linked can compile but fail to resolve at runtime.

## Test/Build Signals
Validation comes from building the shared object variant and verifying callback or exported-variable behavior from the Go side.
