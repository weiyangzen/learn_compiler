# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_tr1.h

## Purpose
Defines a large inventory of property-testing helpers and fixture types used by TR1 and later type-trait/construction tests. It gives the testsuite known examples of classes, enums, unions, conversions, noexcept/throwing constructors, deleted operations, triviality/layout cases, and callable objects.

## Important APIs/data structures
- Meta-check helpers: `test_category`, `test_property`, `test_relationship`.
- Representative types: `ClassType`, `DerivedType`, `FinalType`, `EnumType`, `ConvType`, `AbstractClass`, `PolymorphicClass`, `VirtualDestructorClass`, `UnionType`, incomplete declarations.
- Constructor/exception fixtures such as `ExplicitClass`, `NothrowExplicitClass`, `ThrowExplicitClass`, `ThrowDefaultClass`, copy/move/noexcept/deleted variants.
- Layout/triviality/literal fixtures: `NType`, `TType`, `SLType`, `PODType`, `LType`, `LTypeDerived`, `NLType`.
- Callable/lifetime helpers: `truncate_float`, `truncate_double`, `do_truncate_float_t`, `do_truncate_double_t`, `X`, `check_ret_type`.
- C++11 `construct` namespace with a wide range of construction and conversion edge-case types.
- Later file sections include more fixtures such as move-only/copy-only types and additional construction/property helpers.

## Control flow
- `test_category`, `test_property`, and `test_relationship` compare trait `::value` and nested `::type::value` against expected answers, often across cv-qualified variants.
- Fixture types are mostly declarative; their constructors, deleted members, or inheritance shapes are what matter to trait tests.
- Functor helpers maintain `live_objects` counters so tests can observe object lifetime across wrapper utilities.

## Dependencies
- GNU type-traits extension header `<ext/type_traits.h>`.
- Local `<testsuite_hooks.h>` for `VERIFY` and compatibility macros.

## Integration points
- Shared by TR1 type-traits tests and many later standard trait/construction tests because the fixtures encode edge cases the library must classify correctly.
- The `construct` namespace especially supports `is_constructible`, conversion, and aggregate/list-initialization checks.

## Risks
- Very broad fixture inventory can make it hard to identify which specific type a failing trait test depends on without careful reporting.
- Many declarations are intentionally incomplete or only declared, not defined, because the tests want trait behavior without instantiation; accidental odr-use would fail.
- Language-mode conditionals materially change the available fixtures.

## Test/build signals
- Primarily compile-time support with some runtime counters.
- Strong emphasis on noexcept, deleted special members, triviality, and literal-type distinctions indicates the tests target subtle standard conformance details rather than broad functional behavior.
