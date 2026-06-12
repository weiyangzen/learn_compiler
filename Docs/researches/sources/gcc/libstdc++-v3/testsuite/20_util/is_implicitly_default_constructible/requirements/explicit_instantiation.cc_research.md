# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_implicitly_default_constructible/requirements/explicit_instantiation.cc

## Purpose
This compile-only requirement test explicitly instantiates `std::is_implicitly_default_constructible` under a minimal-include setup. It checks that the trait template can be formed in namespace `std` without pulling in extra testsuite scaffolding and without exposing incomplete declarations.

## Important APIs/Data Structures
- Primary APIs: `std::__is_implicitly_default_constructible`.
- Supporting headers: the file stays intentionally small and relies mostly on `<type_traits>` plus DejaGNU directives.

## Control Flow
The translation unit opens `namespace std`, introduces a simple `test_type`, and explicitly instantiates the target trait template. There is no runtime path; successful parsing and instantiation are the whole pass condition.

## Dependencies
- Harness mode: DejaGNU runs this file as a `compile` test in C++11.
- Direct headers: `type_traits`.
- Extra harness constraints: none beyond the language-level gate encoded by `dg-do`.

## Integration Points
- The file reaches into libstdc++ implementation details, so it is coupled to internal trait layering as well as the public `<type_traits>` surface.
- Harness integration point: the test is self-checking through successful instantiation or `static_assert` evaluation with no external input files.

## Risks
- Coverage is structural rather than semantic: these files can stay green even if value semantics regress elsewhere, as long as the trait type remains instantiable and shaped correctly.

## Test/Build Signals
- Primary signal: `// { dg-do compile { target c++11 } }`.
