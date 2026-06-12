# Research: sources/gcc/libstdc++-v3/include/bits/valarray_before.h

## Purpose
This header provides the front half of libstdc++’s `valarray` expression-template machinery. It defines the operator functors, marker categories, and closure templates that let `valarray` expressions stay lazy while keeping template nesting under control.

## Important APIs/Data Structures
The file begins with unary math functors like `_Abs`, `_Cos`, `_Sin`, `_Log`, and `_Sqrt`, followed by operator functors such as `__unary_plus`, `__negate`, `__plus`, `__minus`, `__multiplies`, bitwise operators, shifts, and logical operators. These function objects are the semantic payload used by later closure types.

The header also establishes the closure scaffolding used throughout `valarray`:

- marker categories such as `_Expr`, `_ValArray`, and `_Constant`,
- closure templates like `_UnClos` and `_BinClos`,
- helper base classes that flatten expression nesting,
- `_ValArrayRef`-style reference selection for storing either values or references safely,
- and slice-related closure support through `_SBase` and `_SClos` at the end of the file.

`_SBase` is important because it shows the general pattern used throughout the subsystem: the generic form stores a reference-like handle to an expression domain plus a selector object, while `_Array` specializations cache lower-level raw-array access data for faster indexed evaluation.

## Control Flow
This header mostly sets up types rather than executing algorithms. Control flow is expressed through template specialization:

- generic closures treat the source as another expression domain,
- `_ValArray` and `_Constant` specializations flatten or simplify representation,
- slice closure specializations choose between generic expression indexing and direct `_Array`-based pointer arithmetic.

That design lets later headers generate operators mechanically while still producing efficient element access for raw-array-backed `valarray` operands.

## Dependencies
The direct dependency is `bits/slice_array.h`. Semantically it also depends on the availability of math functions like `abs`, `cos`, `sin`, `log`, and `sqrt` via ADL or namespace lookup, because the functor objects call those names directly.

## Integration Points
`valarray_before.h` is paired with `valarray_after.h` and `valarray_array.h`. The former consumes the closure/function-object vocabulary to define `_Expr` operators and math wrappers. The latter provides `_Array` and raw-storage operations that some closures specialize for.

The slice closure types here integrate with `slice`, `slice_array`, and the public `valarray` selection operators.

## Risks
This code is template-architecture glue, so the main risks are subtle type-shape errors and accidental increases in template nesting/instantiation complexity. Because the system relies on many partial specializations, a change in one closure type can alter expression flattening and performance across large portions of `valarray`.

The direct use of unqualified math function names is also intentional but delicate: it preserves ADL friendliness, yet it depends on the surrounding namespace/import environment remaining correct.

## Test/Build Signals
Signals are mostly compile-time and semantic:

- complex `valarray` expressions must instantiate without exploding template depth,
- slice/gslice/mask/indexed expressions must compose correctly with lazy expressions,
- unary and binary math/operator wrappers must preserve expected result types,
- and `valarray` conformance tests should exercise expression trees involving arrays, constants, and selected views.

Because this file is preparatory infrastructure, many failures surface later in `valarray_after.h` operator definitions or public `valarray` methods.
