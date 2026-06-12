# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_complete_or_unbounded/memoization.cc

## Purpose
This regression test checks that `std::__is_complete_or_unbounded` is not permanently memoized for a type that changes from incomplete to complete later in the same translation unit. The first assertion expects a negative answer for a forward declaration; the second expects the recomputed positive answer after the definition appears.

## Important APIs/Data Structures
- Primary APIs: `std::__is_complete_or_unbounded`, `std::__type_identity`.
- Local data structures and fixtures: `X`.
- Supporting headers: the file stays intentionally small and relies mostly on `<type_traits>` plus DejaGNU directives.

## Control Flow
A namespace-scope `static_assert` probes `X` before its definition and expects a negative answer. After defining `X`, a second `static_assert` reruns the probe and expects a positive answer, which catches stale memoized completeness results.

## Dependencies
- Harness mode: DejaGNU runs this file as a `compile` test in C++11.
- Direct headers: `type_traits`.
- Extra harness constraints: none beyond the language-level gate encoded by `dg-do`.

## Integration Points
- The file reaches into libstdc++ implementation details, so it is coupled to internal trait layering as well as the public `<type_traits>` surface.
- Harness integration point: the test is self-checking through successful instantiation or `static_assert` evaluation with no external input files.

## Risks
- The internal completeness probe is tightly coupled to SFINAE and compiler warning behavior. Small implementation changes can alter whether instantiations are delayed, memoized, or diagnosed.

## Test/Build Signals
- Primary signal: `// { dg-do compile { target c++11 } }`.
- Compile-time assertions: 2 `static_assert` check(s).
