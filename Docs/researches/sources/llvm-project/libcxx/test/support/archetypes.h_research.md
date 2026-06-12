# Research: sources/llvm-project/libcxx/test/support/archetypes.h

## Purpose
Generates broad families of constructor/assignment archetype types for libc++ tests, covering implicit/explicit, constexpr/non-constexpr, literal/non-literal, throwing/non-throwing, trivial/non-trivial, and counting behaviors.

## Important APIs/Data Structures
`ArchetypeBases` provides `NullBase`, `TestBase`, `ValueBase`, and `TrivialValueBase`. Multiple namespaces include `archetypes.ipp` with different macro definitions to generate families such as `ImplicitTypes`, `ExplicitTypes`, `TestTypes`, `ExplicitTestTypes`, `ConstexprTestTypes`, and `TrivialTestTypes`.

## Control Flow
Base constructors, assignment operators, and destructors update counters or validate moved-from/sentinel values. The included `.ipp` file expands the same archetype matrix under different properties.

## Dependencies
Depends on `<type_traits>`, `<cassert>`, `<initializer_list>`, `test_macros.h`, `test_workarounds.h`, and relative `archetypes.ipp`.

## Integration Points
Used by many libc++ tests that need systematically varied type properties. Variant emplace tests in this work item use `TestTypes::NoCtors`.

## Risks
Macro-driven generation is powerful but easy to break globally. Counter bases assert `alive == 0` during reset, so tests must destroy all objects before resetting.

## Test/Build Signals
Header-only support gated to C++11+. Inclusion must compile all generated archetype families and equality helpers.
