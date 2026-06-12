# Research: sources/gcc/libstdc++-v3/testsuite/tr1/6_containers/hash/requirements/base_classes.cc

## Purpose
Checks that TR1 hash derives from the required `std::unary_function` base class.

## Important APIs/Data Structures
`std::tr1::hash<long>` and `std::unary_function<long, std::size_t>`.

## Control Flow
There is no runtime execution. `test01()` names the hash specialization, the required `unary_function` base, and binds a base-class pointer to the hash object so compilation proves the inheritance relationship.

## Dependencies
Dependencies are `<tr1/functional>`. The regression test also depends on `testsuite_tr1.h` helper traits; runtime checks use `<testsuite_hooks.h>`.

## Integration Points
These files sit on the boundary between public TR1 functional headers and the testsuite’s type-conformance expectations. Together they validate not only callable behavior but also the typedef and inheritance shapes promised by TR1.

## Risks
The tests mostly target interface shape and deterministic same-input behavior. They do not promise distribution quality, collision behavior, ABI compatibility of hash values across builds, or coverage for user-defined types.

## Test/Build Signals
DejaGnu directives are `dg-options "-Wno-deprecated-declarations" ; dg-do compile `. Compile-only files fail at template instantiation or base conversion; runtime files fail only if `VERIFY` detects a type-contract or determinism regression.
