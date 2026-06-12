# Research: sources/gcc/libstdc++-v3/include/bits/valarray_after.h

## Purpose
This header is the back half of libstdc++’s `valarray` expression-template implementation. It defines the `_Expr` wrapper, gslice/indirect-array closures, and the macro-generated unary/binary operators and math functions that turn `valarray` expressions into lazy, composable domains.

## Important APIs/Data Structures
The first major structures are `__detail::_GBase`/`_GClos` for gslice-based closures and `__detail::_IBase`/`_IClos` for indirect-array closures. They store either a reference-like expression domain or an `_Array` specialization plus index data and expose `operator[]`/`size()` over the selected view.

`_Expr<_Clos, _Tp>` is the central lazy-expression wrapper. Its API includes:

- element access and view selection overloads,
- unary operators `+`, `-`, `~`, `!`,
- size/sum/min/max,
- `shift`, `cshift`,
- and `apply` overloads for function pointers.

Below that, a macro layer defines a large set of free operators and math functions that build `_UnClos` and `_BinClos` nodes for expression-expression, expression-constant, expression-valarray, and valarray-valarray combinations. The file covers arithmetic, bitwise, logical, comparison, unary math functions, and binary functions like `atan2` and `pow`.

## Control Flow
`_Expr` itself is intentionally thin. Most methods either delegate directly to the closure or materialize a temporary `valarray<_Tp>` and then defer to public `valarray` functionality:

- slice, gslice, mask, and indirect selection convert `*this` into a `valarray` and call the corresponding public selection operator,
- `shift`, `cshift`, and `apply` do the same,
- `sum` iterates the closure manually,
- `min` and `max` delegate to `__valarray_min` and `__valarray_max`.

The operator/function macros do not evaluate expressions. They construct new closure objects referencing the operand domains, so evaluation remains lazy until a concrete `valarray` or scalar result is requested.

## Dependencies
This file depends on the closure vocabulary and helper functors established in `valarray_before.h`, and on the raw-array helpers in `valarray_array.h`. It also relies on `slice`, `gslice`, `valarray<bool>`, `valarray<size_t>`, and math/operator functor types defined earlier in the `valarray` subsystem.

## Integration Points
`valarray_after.h` is the bridge between low-level closures and the user-visible algebra of `std::valarray`. Public operators and math wrappers ultimately come from the macros here, while concrete execution still uses `valarray_array.h` helpers and public `valarray` constructors/methods.

The closure specializations for gslice and indirect selection connect directly to `gslice_array` and `indirect_array` semantics.

## Risks
This is a dense expression-template layer, so risks cluster around type composition and accidental eager evaluation. The code intentionally materializes temporaries for some view/manipulation operations but keeps operator composition lazy; changing those boundaries can affect both correctness and performance.

The macro-generated operator set is broad, which raises the chance of mismatched result-type plumbing or an overlooked specialization path. Because the closures can reference other closures recursively, lifetime and aliasing assumptions must stay consistent with the broader `valarray` design.

## Test/Build Signals
Key signals are `valarray` conformance tests that combine:

- chained arithmetic/logical expressions,
- unary math wrappers,
- gslice, mask, and indirect selections,
- scalar reductions like `sum`, `min`, and `max`,
- and assignment into concrete `valarray` storage.

Build-time template failures are possible, but the more important signals are semantic tests that ensure the lazy expression graph produces the same observable results as eager elementwise evaluation.
