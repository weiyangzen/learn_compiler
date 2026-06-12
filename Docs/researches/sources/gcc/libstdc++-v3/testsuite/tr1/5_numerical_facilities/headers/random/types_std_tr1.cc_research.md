# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/headers/random/types_std_tr1.cc

## Purpose
This file is a compile-only namespace export check for `<tr1/random>`. It verifies that at least `random_device` and `bernoulli_distribution` are exposed from `std::tr1` and can be re-exported into another namespace with `using` declarations.

## Important APIs/Data Structures
- `std::tr1::random_device`.
- `std::tr1::bernoulli_distribution`.
- `namespace gnu` re-exports both names, which is enough to detect missing declarations or incorrect namespaces.

## Control Flow
- The file includes `<tr1/random>` and opens a test namespace `gnu`.
- Inside `gnu`, it writes `using std::tr1::random_device;` and `using std::tr1::bernoulli_distribution;`.
- Compilation is the whole test; there is no runtime path.

## Dependencies
- Depends solely on `<tr1/random>` for the public names being imported.
- No testsuite runtime hooks are needed because success is determined during compilation.

## Integration Points
- Checks the visibility of TR1 names from consumer code that wants to re-export them or alias them into another namespace.
- Complements the larger synopsis test by proving specific names are usable in `using` declarations.

## Risks
- Only two names are sampled, so other namespace-export mistakes in `<tr1/random>` could still exist.
- This does not validate constructors, members, or overload behavior.

## Test/Build Signals
- Contains `dg-do compile`, making it a pure compile-surface check.
- The file has no `main` or assertions because declaration usability is the only requirement.
