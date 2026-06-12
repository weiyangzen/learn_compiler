# Research: sources/llvm-project/libcxx/include/__iterator/incrementable_traits.h

## Purpose
Defines `incrementable_traits` and `iter_difference_t` for deriving iterator difference types.

## Important APIs/Data Structures
Provides primary and pointer specializations of `incrementable_traits`, detection of nested `difference_type`, subtraction-result fallback for weakly incrementable types, and `iter_difference_t` alias in C++20.

## Control Flow
Trait resolution prefers pointer `ptrdiff_t`, then a nested `difference_type`, then a signed version of `operator-` result when available. The alias unwraps `iterator_traits` specializations when needed.

## Dependencies
Uses ptrdiff_t, concepts for primary-template detection, integral/sign traits, void_t, and iterator forward declarations. Observed includes in this header: `__concepts/arithmetic.h`, `__concepts/primary_template.h`, `__config`, `__cstddef/ptrdiff_t.h`, `__type_traits/conditional.h`, `__type_traits/is_object.h`, `__type_traits/make_signed.h`, `__type_traits/remove_cvref.h`, `__utility/declval.h`. Feature/availability gates observed: C++20.

## Integration Points
Central to ranges concepts, iterator_traits, counted_iterator, distance/advance, and all iterator adaptors needing difference types.

## Risks
Incorrect fallback can make non-iterators appear incrementable or choose an unsigned difference. Incomplete iterator_traits interactions affect many concept checks.

## Test/Build Signals
Cover pointers, const pointers, iterators with nested difference_type, subtraction-only iterators, unsigned subtraction results, primary/custom iterator_traits, and negative SFINAE cases.
