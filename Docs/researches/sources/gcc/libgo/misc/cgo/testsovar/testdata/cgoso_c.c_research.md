# Research: sources/gcc/libgo/misc/cgo/testsovar/testdata/cgoso_c.c

## Purpose
This file defines a shared-library exported C variable for the testsovar regression.

## Important APIs/Data Structures
The only symbol is `const char *exported_var = "Hello world";`.

## Control Flow
There is no control flow; the translation unit exists solely to place a global variable in the shared object.

## Dependencies
It depends on the companion header and shared-library build wiring.

## Integration Points
The testsovar harness uses this file to verify that Go can import and read C variables from a shared object, not just call functions.

## Risks
Variable import/export behavior differs more across platforms than function calls do, so this small file is valuable precisely because it isolates that loader behavior.

## Test/Build Signals
Validation comes from building the shared object variant and verifying callback or exported-variable behavior from the Go side.
