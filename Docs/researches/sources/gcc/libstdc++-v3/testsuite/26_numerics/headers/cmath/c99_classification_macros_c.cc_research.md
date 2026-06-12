# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/headers/cmath/c99_classification_macros_c.cc

## Purpose
Header conformance coverage that checks overload visibility, namespace exposure, deprecation state,
linkage, or defect-report behavior for the C/C++ numeric headers under the requested language mode.

## Important APIs/Data Structures
Direct header dependencies declared in the file: `<math.h>`.

## Control Flow
The file is compile-only and relies on successful parsing/instantiation rather than a runtime
driver.

## Dependencies
Standard headers in play: `<math.h>`.
DejaGnu directives constrain how the test is consumed: `dg-do compile`; `dg-excess-errors "" {
target uclibc`; `dg-add-options no_pch`.

## Integration Points
Integrates with the libstdc++ testsuite harness as a narrow contract check for the standard-library
facility named by the file path.

## Risks
The main regression risk is accidental broadening or narrowing of the tested overload set, which
this file catches through small but targeted inputs and compile-mode constraints.

## Test/Build Signals
Primary harness mode: compile-only checking.
