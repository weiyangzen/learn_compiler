# Research: sources/llvm-project/libcxx/include/__iterator/iterator_traits.h

## Purpose
Defines iterator category tags, `std::iterator_traits`, and C++20 iterator associated-type aliases such as `iter_value_t`, `iter_reference_t`, `iter_rvalue_reference_t`, and common reference helpers.

## Important APIs/Data Structures
Includes category tag structs, primary `iterator_traits`, pointer specializations, internal member-detection/deduction templates, `__has_*_iterator_category` traits, and C++20 concepts/aliases for dereference and associated types.

## Control Flow
For C++20, the header first detects dereference/value/difference/reference/pointer/category members and Cpp17 iterator expressions, then builds `iterator_traits` either from explicit members or deduced fallbacks. Pointer specializations provide contiguous/random-access categories.

## Dependencies
Uses many concepts and type traits, `incrementable_traits`, `readable_traits`, tuple_element for pair integration, ptrdiff_t, and declval. Observed includes in this header: `__concepts/arithmetic.h`, `__concepts/constructible.h`, `__concepts/convertible_to.h`, `__concepts/copyable.h`, `__concepts/equality_comparable.h`, `__concepts/primary_template.h`, `__concepts/same_as.h`, `__concepts/totally_ordered.h`, `__config`, `__cstddef/ptrdiff_t.h`, `__fwd/pair.h`, `__iterator/incrementable_traits.h`, `__iterator/readable_traits.h`, `__tuple/tuple_element.h`, `__type_traits/common_reference.h`, `__type_traits/conditional.h`, `__type_traits/detected_or.h`, `__type_traits/disjunction.h`, `__type_traits/integral_constant.h`, `__type_traits/is_convertible.h`, `__type_traits/is_object.h`, `__type_traits/is_reference.h`, `__type_traits/is_referenceable.h`, `__type_traits/nat.h`, `__type_traits/remove_const.h`, `__type_traits/remove_cv.h`, `__type_traits/remove_cvref.h`, `__type_traits/void_t.h`, `__utility/declval.h`. Feature/availability gates observed: C++23, C++20.

## Integration Points
Foundational for nearly every iterator utility, classic algorithms, ranges concepts, and adaptor category reporting.

## Risks
This is high blast-radius code: deduction rules affect overload resolution, algorithm complexity dispatch, and concept satisfaction. Pointer and proxy-reference handling are especially sensitive.

## Test/Build Signals
Run broad iterator traits conformance across raw pointers, legacy iterators, C++20 iterators without typedefs, proxy references, custom pointer/reference members, category deduction, contiguous tags, and negative compile tests.
