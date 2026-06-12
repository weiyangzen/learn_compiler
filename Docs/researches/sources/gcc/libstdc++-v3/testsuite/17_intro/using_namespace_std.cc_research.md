# Research: sources/gcc/libstdc++-v3/testsuite/17_intro/using_namespace_std.cc

## Purpose
This compile-only test confirms that `std` is an actual namespace that can be targeted by a `using namespace std;` directive in user code.

## Important APIs/Data Structures
The only exercised API is inclusion of `<new>` followed by a `using namespace std;` inside a user namespace.

## Control Flow
The compiler parses the include and namespace directive; success means the standard namespace is declared as expected.

## Dependencies
Dependencies are minimal: `<new>` and the compile driver.

## Integration Points
It is a basic namespace-shape sanity check for the public library surface.

## Risks
Narrow scope and compile-only by design.

## Test/Build Signals
Compile-only signal: // { dg-do compile }.
