# Research: sources/llvm-project/libcxx/include/__ranges/adjacent_transform_view.h

## Purpose
Implements the C++23 `views::adjacent_transform<N>` and `views::pairwise_transform` adaptors, applying a callable to each sliding window of `N` adjacent elements.

## Important APIs/Data Structures
`adjacent_transform_view<_View, _Fn, _Np>` stores an `adjacent_view<_View, _Np> __inner_` and `__movable_box<_Fn> __fun_`. It defines nested iterator and sentinel types, helper `__apply_n`, size forwarding, and adaptor CPOs.

## Control Flow
Construction wraps the base in `adjacent_view` and stores the callable. Iterators hold a parent pointer and an inner adjacent iterator; dereference uses `std::apply` over the adjacent iterator array and invokes the function with dereferenced elements. Movement, comparison, and distance delegate to the inner iterator or sentinel.

## Dependencies
Depends on `adjacent_view`, `zip_transform_view` for the `N == 0` adaptor case, movable boxes, invocation concepts, iterator operations, range adaptors, and tuple/application utilities.

## Integration Points
Exposed through `ranges::views::adjacent_transform<N>` and `pairwise_transform`. It composes directly with `views::all_t`, `adjacent_view`, and range adaptor closure piping.

## Risks
Const overload constraints and callable referenceability are subtle. Iterator category is downgraded to input when the callable returns a non-reference. The parent pointer means iterators depend on the view object's lifetime.

## Test/Build Signals
Tests should cover `N == 0`, pairwise transform, move-only callables, const and non-const iteration, category propagation, sized ranges, pipe syntax, and callable results that are values versus references.
