# Research: sources/llvm-project/libcxx/include/__iterator/projected.h

## Purpose
Defines C++20 `std::projected` and its indirect result helper for ranges constraints.

## Important APIs/Data Structures
Provides `indirect_result_t<F, Is...>` and `projected<I, Proj>` with `value_type` and `difference_type` members.

## Control Flow
No runtime flow; it computes the result of invoking a projection on iterator references and packages that projected reference type for concept checks.

## Dependencies
Uses functional invoke, iterator concepts/readable traits, and incrementable traits. Observed includes in this header: `__config`, `__iterator/concepts.h`, `__iterator/incrementable_traits.h`, `__type_traits/remove_cvref.h`. Feature/availability gates observed: C++20.

## Integration Points
Used throughout ranges algorithm constraints for comparator and predicate projections.

## Risks
Projection result computation must remain SFINAE-friendly. Wrong `value_type` or difference propagation can affect constraint satisfaction.

## Test/Build Signals
Cover identity and custom projections, proxy references, non-invocable projections, multiple iterator result helpers, and algorithms constrained with `projected`.
