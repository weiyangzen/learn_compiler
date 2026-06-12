# Research: sources/gcc/libstdc++-v3/testsuite/17_intro/headers/c++1998/all_attributes.cc

## Purpose
This compile-only test verifies that a header aggregate remains robust when common attribute-like identifiers such as `noreturn` and `unused` are macro-defined before inclusion.

## Important APIs/Data Structures
The main mechanism is a set of poison-like macro definitions followed by inclusion of `<bits/extc++.h>` and `<cxxabi.h>`. There are no local runtime APIs.

## Control Flow
Compilation succeeds only if public headers avoid relying on the raw identifiers that were macroized here, or otherwise protect themselves appropriately.

## Dependencies
Dependencies are the aggregate extension headers, target-specific exceptions like the ARM `unused` case, and the dg compile driver.

## Integration Points
It integrates with macro hygiene for public headers and catches collisions with system or user code that predefines common attribute tokens.

## Risks
This kind of macro poisoning is intentionally adversarial and can be target-sensitive. It validates a specific set of names, not all possible macro collisions.

## Test/Build Signals
Compile-only dg signal: // { dg-do compile }.
