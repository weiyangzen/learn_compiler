# Research: sources/gcc/libstdc++-v3/testsuite/tr1/6_containers/hash/requirements/explicit_instantiation.cc

## Purpose
Checks that all required TR1 hash specializations can be explicitly instantiated.

## Important APIs/Data Structures
`template class std::tr1::hash<...>` across arithmetic, pointer, and string types.

## Control Flow
There is no runtime flow. The file is a list of explicit template instantiations, so the compiler must prove that every required specialization is legal.

## Dependencies
Dependencies are `<string>`, `<tr1/functional>`. The regression test also depends on `testsuite_tr1.h` helper traits; runtime checks use `<testsuite_hooks.h>`.

## Integration Points
These files sit on the boundary between public TR1 functional headers and the testsuite’s type-conformance expectations. Together they validate not only callable behavior but also the typedef and inheritance shapes promised by TR1.

## Risks
The tests mostly target interface shape and deterministic same-input behavior. They do not promise distribution quality, collision behavior, ABI compatibility of hash values across builds, or coverage for user-defined types.

## Test/Build Signals
DejaGnu directives are `dg-do compile `. Compile-only files fail at template instantiation or base conversion; runtime files fail only if `VERIFY` detects a type-contract or determinism regression.
