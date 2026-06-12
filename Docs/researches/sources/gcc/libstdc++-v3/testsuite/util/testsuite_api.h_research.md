# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_api.h

## Purpose
Defines miscellaneous helper types used by the libstdc++ testsuite to probe API requirements, exception hierarchies, overloaded-address behavior, default constructibility, hashing, and move/copy constraints.

## Important APIs/Data Structures
- Exception hierarchy probes: `bad_non_virtual`, `diamond_derivation_base`, and `diamond_derivation<Exception, DefaultCons>`.
- Requirement-test types: `NonDefaultConstructible`, `NonDefaultConstructible_hash`, and arithmetic/comparison overloads for it.
- Generator helper: `void_function<Result>` with a specialization for `NonDefaultConstructible`.
- Address-of probe types: `OverloadedAddressAux`, `OverloadedAddress`, and `OverloadedAddress_hash`.
- C++11-only move-only type: `NonCopyConstructible`.

## Control Flow
- `diamond_derivation<...>::test()` throws a synthetic multiply-derived exception and verifies that catching as `std::exception` fails, exposing non-virtual inheritance behavior.
- Most other types are passive requirement probes whose behavior is defined by trivial operators or constructors.

## Dependencies
- `<exception>`.
- `testsuite_hooks.h` for `VERIFY`.

## Integration Points
- Intended for reuse across many independent tests that need pathological or narrowly specified types.
- Lets container, algorithm, exception, and utility tests validate standard requirements without redefining helper types locally.

## Risks
- Several helper operators return intentionally unhelpful values (for example `operator==` always false), which is correct for requirement probing but unsuitable outside that context.
- The exception-hierarchy tests encode libstdc++ expectations specifically and may not generalize.

## Test/Build Signals
- Primarily compile-time and behavioral scaffolding.
- Runtime checks occur in helpers like `diamond_derivation::test()` through `VERIFY`.
- The diversity of types here signals broad intended reuse rather than one focused subsystem.
