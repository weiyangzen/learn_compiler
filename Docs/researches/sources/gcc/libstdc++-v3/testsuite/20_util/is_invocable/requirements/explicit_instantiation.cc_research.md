# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_invocable/requirements/explicit_instantiation.cc

## Purpose
This compile-only requirement test explicitly instantiates `std::is_invocable` under a minimal-include setup. It checks that the trait template can be formed in namespace `std` without pulling in extra testsuite scaffolding and without exposing incomplete declarations.

## Important APIs/Data Structures
- Primary API: `std::is_invocable`.
- Local data structures and fixtures: `test_type`.
- Supporting headers: the file stays intentionally small and relies mostly on `<type_traits>` plus DejaGNU directives.

## Control Flow
The translation unit opens `namespace std`, introduces a simple `test_type`, and explicitly instantiates the target trait template. There is no runtime path; successful parsing and instantiation are the whole pass condition.

## Dependencies
- Harness mode: DejaGNU runs this file as a `compile` test in C++17.
- Direct headers: `type_traits`.
- Extra harness constraints: none beyond the language-level gate encoded by `dg-do`.

## Integration Points
- The file is part of the libstdc++ `20_util` testsuite and directly validates the `std::is_invocable` contract exposed from `<type_traits>`.
- Harness integration point: the test is self-checking through successful instantiation or `static_assert` evaluation with no external input files.

## Risks
- Coverage is structural rather than semantic: these files can stay green even if value semantics regress elsewhere, as long as the trait type remains instantiable and shaped correctly.

## Test/Build Signals
- Primary signal: `// { dg-do compile { target c++17 } }`.
