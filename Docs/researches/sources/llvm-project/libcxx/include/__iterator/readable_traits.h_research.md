# Research: sources/llvm-project/libcxx/include/__iterator/readable_traits.h

## Purpose
Defines `indirectly_readable_traits` and `iter_value_t` for deriving iterator value types.

## Important APIs/Data Structures
Provides specializations for arrays, pointers, const-qualified types, types with `value_type`, types with `element_type`, and SFINAE handling for conflicts; C++20 exposes `iter_value_t`.

## Control Flow
Trait resolution strips cv where appropriate, maps arrays and pointers to element type, and otherwise selects a nested `value_type` or `element_type` when unambiguous.

## Dependencies
Uses array extent/removal traits, concepts primary-template detection, `is_object`, `is_same`, remove_cv, and conditional/enable_if helpers. Observed includes in this header: `__concepts/primary_template.h`, `__concepts/same_as.h`, `__config`, `__type_traits/conditional.h`, `__type_traits/is_array.h`, `__type_traits/is_object.h`, `__type_traits/remove_cv.h`, `__type_traits/remove_cvref.h`, `__type_traits/remove_extent.h`. Feature/availability gates observed: C++20.

## Integration Points
Feeds iterator_traits, iterator concepts, projected, and ranges algorithm associated type calculations.

## Risks
Ambiguous `value_type`/`element_type` handling must remain SFINAE-friendly. Accepting non-object pointer types would violate standard rules.

## Test/Build Signals
Cover arrays, pointers, const pointers, smart-pointer-like element_type, container-like value_type, conflicting nested types, iterator_traits interaction, and negative cases.
