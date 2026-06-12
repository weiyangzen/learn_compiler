# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_invocable/incomplete_args_neg.cc

## Purpose
This negative compile-time test confirms `std::is_invocable` rejects incomplete types in exactly the cases where libstdc++ expects the implementation or compiler builtin to require completeness. The DejaGNU directives encode the expected hard error and mark nearby reference-preserving forms that must stay accepted.

## Important APIs/Data Structures
- Primary APIs: `std::is_invocable`, `std::is_invocable_r`.
- Local data structures and fixtures: `X`.
- Supporting headers: the file stays intentionally small and relies mostly on `<type_traits>` plus DejaGNU directives.

## Control Flow
The file forward-declares one or more types and then instantiates the trait in a `test01()` or `test02()` function on forms that should require completeness. DejaGNU matches the expected error site, while `dg-bogus` markers protect nearby forms that must not start failing.

## Dependencies
- Harness mode: DejaGNU runs this file as a `compile` test in C++17.
- Direct headers: `type_traits`.
- Extra harness constraints: `// { dg-error "must be a complete class" "" { target *-*-* } 0 }`; `// { dg-prune-output "invalid use of incomplete type" }`.

## Integration Points
- The file is part of the libstdc++ `20_util` testsuite and directly validates the `std::is_invocable` contract exposed from `<type_traits>`.
- Diagnostic integration point: the test depends on specific incomplete-type failures reaching DejaGNU at the annotated source locations.

## Risks
- The test is coupled to diagnostic behavior around incomplete types; implementation refactors that change where the error originates can require harness updates even when semantics remain correct.
- The harness filters expected noise explicitly, which means diagnostic wording shifts can cause maintenance churn.

## Test/Build Signals
- Primary signal: `// { dg-do compile { target c++17 } }`.
- Expected diagnostics: `// { dg-error "must be a complete class" "" { target *-*-* } 0 }`.
- Additional harness notes: `// { dg-prune-output "invalid use of incomplete type" }`.
