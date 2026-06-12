# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/stable_partition/requirements/explicit_instantiation/pod.cc

## Purpose
Forces explicit template instantiation of `stable_partition` for representative iterator and value types, guarding template viability and overload availability.

## Important APIs/Data Structures
- Algorithm and concept surface: `stable_partition`, `pointer_to_unary_function`.
- Headers in play: `<algorithm>`, `<testsuite_character.h>`.

## Control Flow
- The translation unit is compile-only and succeeds or fails based on template instantiation, overload resolution, or preprocessing checks.
- Control flow is intentionally trivial because the explicit instantiation declaration is the real test payload.

## Dependencies
- DejaGnu directives: `{ dg-options "-Wno-deprecated-declarations"`; `{ dg-do compile`; `{ dg-require-effective-target hosted`.
- Direct includes: `<algorithm>`, `<testsuite_character.h>`.
- The file depends on libstdc++ testsuite support headers for iterator wrappers, assertion macros, generated containers, or instrumented helper types.

## Integration Points
- The testcase integrates with the public libstdc++ `<algorithm>` surface through `stable_partition` and related overloads, not private implementation details.
- Explicit instantiation or legacy callable forms make it relevant to ABI-facing template declarations as well as algorithm semantics.

## Risks
- Compile-only instantiation checks do not prove runtime semantics, so they mainly guard interface viability.

## Test/Build Signals
- Build/run mode is specified by: `{ dg-options "-Wno-deprecated-declarations"`; `{ dg-do compile`; `{ dg-require-effective-target hosted`.
- Additional DejaGnu options/requirements constrain the environment to the intended standard mode or platform capabilities.
