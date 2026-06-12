# Research: sources/llvm-project/libcxx/include/__iterator/iter_move.h

## Purpose
Defines C++20 `std::ranges::iter_move`, the customization point for moving from an iterator reference.

## Important APIs/Data Structures
CPO object `ranges::iter_move` dispatches to ADL `iter_move`, otherwise moves or forwards `*i` depending on whether dereference returns an lvalue reference. It also exposes helper traits for noexcept/result type.

## Control Flow
Dispatch order is ADL customization first, then dereference fallback. The fallback returns `std::move(*i)` for lvalue references and `*i` for prvalue/proxy references.

## Dependencies
Uses concepts/class-or-enum checks, dereference traits, move/forward, type traits, and ADL poison-pill machinery. Observed includes in this header: `__concepts/class_or_enum.h`, `__config`, `__iterator/iterator_traits.h`, `__type_traits/is_reference.h`, `__type_traits/is_referenceable.h`, `__type_traits/remove_cvref.h`, `__utility/declval.h`, `__utility/forward.h`, `__utility/move.h`, `__undef_macros`. Feature/availability gates observed: C++20.

## Integration Points
Used by ranges algorithms and iterator adaptors such as move/reverse/common/counted iterators to customize move semantics.

## Risks
ADL dispatch must be constrained to class/enum iterator types and avoid hijacking unrelated functions. Incorrect value-category handling breaks proxy iterators.

## Test/Build Signals
Cover ADL-customized iterators, raw pointers, proxy dereference returning prvalues, noexcept propagation, deleted/ill-formed customizations, and use through iterator adaptors.
