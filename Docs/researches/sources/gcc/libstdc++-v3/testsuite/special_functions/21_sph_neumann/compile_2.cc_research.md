# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/21_sph_neumann/compile_2.cc

## Purpose
Validates the `<math.h>` exposure path for spherical Neumann functions in compile-only mode.

## Important APIs/Data Structures
It calls the global `sph_neumann`, `sph_neumannf`, and `sph_neumannl` names with representative arguments.

## Control Flow
`test01` constructs a small input set and emits each function call once so the test passes or fails entirely at compile time.

## Dependencies
Its only header dependency is `<math.h>`, plus the testsuite compile directive and special-functions opt-in macro.

## Integration Points
This file complements the `<cmath>` variant by asserting that the C header route remains usable.

## Risks
Like the other compile-only checks, it gives no signal about accuracy or runtime edge cases.

## Test/Build Signals
Successful translation under the `dg-do compile { target c++11 }` directive is the intended signal.
