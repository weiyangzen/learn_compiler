# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/headers/cmath/c99_classification_macros_c++98.cc

## Purpose
Header conformance coverage that checks overload visibility, namespace exposure, deprecation state,
linkage, or defect-report behavior for the C/C++ numeric headers under the requested language mode.

## Important APIs/Data Structures
Entry/test functions present: `main`.
Direct header dependencies declared in the file: `<cmath>`.

## Control Flow
Runtime flow is minimal: `main` performs the check directly or calls a single focused helper before
returning success.

## Dependencies
Standard headers in play: `<cmath>`.
DejaGnu directives constrain how the test is consumed: `dg-options "-std=gnu++98"`; `dg-do compile {
target c++98_only`; `dg-excess-errors "" { target uclibc`.

## Integration Points
Integrates with the libstdc++ testsuite harness as a narrow contract check for the standard-library
facility named by the file path.

## Risks
The main regression risk is accidental broadening or narrowing of the tested overload set, which
this file catches through small but targeted inputs and compile-mode constraints.

## Test/Build Signals
Primary harness mode: compile-only checking.
Build gating and expectations: `dg-options "-std=gnu++98"`; `dg-do compile { target c++98_only`.
