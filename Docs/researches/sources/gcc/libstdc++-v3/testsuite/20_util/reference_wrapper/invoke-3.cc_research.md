# Research: sources/gcc/libstdc++-v3/testsuite/20_util/reference_wrapper/invoke-3.cc

## Purpose
Exercises `std::reference_wrapper` invocation forwarding for free functions, member pointers, function objects, qualifiers, and exception specifications.
This is a compile-time semantic coverage; The file is compile-only and expresses the contract through type formation, `static_assert`, or overload-resolution checks.

## Important APIs/Data Structures
- Primary library surface: `std::reference_wrapper`.
- Public headers under test: `<functional>`.
- Local helper types: `ABC`, `Concrete`.

## Control Flow
- There is no runtime path; successful parsing and instantiation is itself the pass condition.

## Dependencies
- Standard library dependencies: `<functional>`.

## Integration Points
- This case plugs into the broader `reference_wrapper` matrix that covers construction, invocation, deduction, common-reference behavior, and diagnostics.

## Risks
- The test is small, but it still depends on public-header behavior remaining stable across language modes and target-specific harness options.

## Test/Build Signals
- Harness mode: `compile { target c++11 `.
- Language mode signal: `c++11`.
