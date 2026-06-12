# Research: sources/gcc/libstdc++-v3/testsuite/18_support/byte/global_neg.cc

## Purpose
This negative compile test verifies that the C header `<stddef.h>` does not expose `byte` or `std::byte` declarations in a way that would blur the C/C++ boundary.

## Important APIs/Data Structures
The file includes `<stddef.h>`, then declares a plain `byte` object and a `using std::byte;` directive, both of which are expected to fail.

## Control Flow
Compilation succeeds only if the expected diagnostics are produced, proving that `std::byte` remains confined to the proper C++ standard-library header surface.

## Dependencies
Dependencies are `<stddef.h>`, C++17 mode, and expected-error dg annotations.

## Integration Points
It protects header layering and namespace discipline around `std::byte`.

## Risks
Diagnostic-text sensitive but otherwise structurally simple.

## Test/Build Signals
Negative compile signal: // { dg-options "-O0" }; // { dg-do compile { target c++17 } }.
