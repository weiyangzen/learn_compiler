# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_complete_or_unbounded/memoization_neg.cc

## Purpose
This negative regression test ensures an earlier completeness probe does not poison later diagnostics for unrelated traits. It first triggers `std::is_move_constructible<X>` on an incomplete type, then defines `X`, and finally verifies that a later constructibility query is not incorrectly rejected as if the type were still incomplete.

## Important APIs/Data Structures
- Primary APIs: `std::is_move_cons`, `std::is_move_constructible`, `std::is_default_constructible`.
- Local data structures and fixtures: `X`.
- Supporting headers: the file stays intentionally small and relies mostly on `<type_traits>` plus DejaGNU directives.

## Control Flow
The first namespace-scope constant expression intentionally queries a move-constructibility trait on incomplete `X` and expects the diagnostic. After `X` is defined, a second constant expression asks a different constructibility trait and must no longer inherit the earlier incomplete-type failure.

## Dependencies
- Harness mode: DejaGNU runs this file as a `compile` test in C++11.
- Direct headers: `type_traits`.
- Extra harness constraints: `// { dg-prune-output "must be a complete" }`; `// { dg-prune-output "'value' is not a member of 'std::is_move_cons" }`; `// { dg-prune-output "invalid use of incomplete type" }`.

## Integration Points
- The file reaches into libstdc++ implementation details, so it is coupled to internal trait layering as well as the public `<type_traits>` surface.
- Harness integration point: the test is self-checking through successful instantiation or `static_assert` evaluation with no external input files.

## Risks
- The internal completeness probe is tightly coupled to SFINAE and compiler warning behavior. Small implementation changes can alter whether instantiations are delayed, memoized, or diagnosed.
- The harness filters expected noise explicitly, which means diagnostic wording shifts can cause maintenance churn.

## Test/Build Signals
- Primary signal: `// { dg-do compile { target c++11 } }`.
- Additional harness notes: `// { dg-prune-output "must be a complete" }`; `// { dg-prune-output "'value' is not a member of 'std::is_move_cons" }`; `// { dg-prune-output "invalid use of incomplete type" }`.
