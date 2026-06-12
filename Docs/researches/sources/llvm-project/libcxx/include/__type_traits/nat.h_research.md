# Research: sources/llvm-project/libcxx/include/__type_traits/nat.h

## Purpose
Defines `__nat`, an internal sentinel type used in SFINAE contexts to represent an impossible or invalid overload result.

## Important APIs/Data Structures
`struct __nat` has assignment deleted, preventing accidental use as a regular value type.

## Control Flow
There is no algorithmic flow; the type appears in unevaluated or overload-resolution paths as a marker.

## Dependencies
Only depends on `__config`.

## Integration Points
Used by older detection machinery and overload sets to signal substitution failure or a non-callable candidate.

## Risks
If it leaks into public diagnostics, errors can be cryptic. It should remain an implementation detail and not be instantiated for runtime use.

## Test/Build Signals
Compile tests indirectly validate it through traits that use sentinel overloads; no runtime tests are expected.
