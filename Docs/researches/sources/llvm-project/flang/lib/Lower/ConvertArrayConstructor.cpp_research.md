# Research: sources/llvm-project/flang/lib/Lower/ConvertArrayConstructor.cpp

## Purpose

`ConvertArrayConstructor.cpp` lowers Fortran array constructors from evaluate expressions into HLFIR/FIR entities. It implements three lowering strategies and a strategy-selection pass that balances generality, optimization opportunity, and compile-time IR size.

The supported strategies are runtime-managed temporaries, inline allocated temporaries, and an `hlfir.elemental` representation for a pure single-implied-do scalar expression. The file also handles implied-do scoping, type and length parameter collection, cleanup attachment, and special exactly-once lowering for array constructors inside masked `where` expressions.

## Important APIs/Data Structures

- `StrategyBase` manages implied-do variable binding in `SymMap` and cleanup scopes in `StatementContext`.
- `InlinedTempStrategyImpl<hasLoops>` allocates a homogeneous scalar stack temporary and pushes scalar values directly into it. It has loop-capable and loopless aliases: `InlinedTempStrategy` and `LooplessInlinedTempStrategy`.
- `AsElementalStrategy` lowers `[(scalar_expr(i), i=l,u,s)]`-style constructors to `hlfir.elemental`, computing the implied-do variable from the elemental index.
- `RuntimeTempStrategy` uses runtime array-constructor APIs to grow/fill an allocatable temporary, supporting unknown extents, missing length parameters, array-valued elements, records, and more complex cases.
- `ArrayCtorLoweringStrategy` wraps the strategy variant and dispatches `pushValue`, `startImpliedDo`, scope hooks, and finish calls.
- `LengthAndTypeCollector<T>` computes the FIR element type and, where possible, length parameter MLIR values for numeric/logical, derived, and character constructors.
- `ArrayCtorAnalysis` inspects constructor values without generating IR to detect implied-do presence, array-valued expressions, perfect loop nests, single pure scalar expressions, and strategy eligibility.
- `ArrayConstructorBuilder<T>::gen(...)` is the public entry point instantiated for all specific evaluate types.

## Control Flow

Lowering begins in `ArrayConstructorBuilder<T>::gen`. If the builder is inside an HLFIR where-masked expression and not already inside `hlfir.exactly_once`, it creates an `hlfir.exactly_once` region, recursively lowers the constructor there, emits cleanup in that region, and returns the region result or a declared variable wrapper as needed.

For normal lowering, `gen` calls `selectArrayCtorLoweringStrategy`. That function attempts to compute the rank-one constructor extent from `GetContextFreeShape`. Constant extents become static sequence extents and index constants; side-effect-free nonconstant extents are lowered before constructor values. It then collects element type and length parameters, runs `ArrayCtorAnalysis`, forms a `fir::SequenceType`, and chooses a strategy:

- Runtime strategy when extent is unavailable, length parameters require evaluating an element, any element is array-valued, or the element type is a record.
- Elemental strategy when the constructor is one pure scalar expression inside one implied-do and extent/lengths are precomputed.
- Loop-capable inline strategy when implied-do loops exist but elemental lowering is not eligible.
- Loopless inline strategy for scalar element lists without implied-do loops.

After strategy selection, `gen` visits each array-constructor value. Expression values are lowered with `convertExprToHLFIR`, trivial scalars are loaded, and the strategy receives the value. Implied-do values lower bounds and stride, create the strategy-specific loop or elemental body, bind the implied-do variable in `SymMap`, recursively lower nested values, end the scope, and restore the insertion point. Finally, the strategy produces an `hlfir::Entity`, and `gen` attaches an `hlfir.destroy` cleanup for the resulting expression.

## Dependencies

The file depends on evaluate expressions and array constructor structures, `AbstractConverter`, `ConvertExprToHLFIR`, `ConvertType`, `StatementContext`, `SymbolMap`, FIR builder helpers, HLFIR tools and ops, runtime array-constructor builder APIs, runtime RTBuilder support, temporary storage helpers, and TODO/fatal-error utilities.

It uses FIR operations such as `fir.do_loop`, heap temporaries, boxes, stores, shape generation, and type conversion. It uses HLFIR operations such as `hlfir.elemental`, `hlfir.yield_element`, `hlfir.as_expr`, `hlfir.declare`, `hlfir.destroy`, `hlfir.exactly_once`, and `hlfir.yield`.

## Integration Points

`ArrayConstructorBuilder<T>::gen` is called by expression lowering when an evaluate array constructor is encountered. It integrates with `SymMap` to bind ac-implied-do indices, with `StatementContext` to manage expression temporaries and cleanup lifetimes, with `ConvertExprToHLFIR` for lowering each ac-value, and with runtime support when the constructor cannot be allocated and filled inline.

The `hlfir.elemental` strategy is an optimization-facing integration point: it exposes the constructor as a function of indices, improving opportunities for temporary elision when combined with elemental expressions or array assignments. The runtime strategy integrates with `fir::runtime::genInitArrayConstructorVector`, `genPushArrayConstructorSimpleScalar`, and `genPushArrayConstructorValue` for fully general behavior.

## Risks

Strategy selection is correctness-critical. Choosing inline or elemental lowering when extents, length parameters, purity, or scalar-only assumptions are invalid can duplicate side effects, allocate incorrectly sized temporaries, or mis-handle character/PDT lengths.

`AsElementalStrategy` is intentionally narrow and assumes one implied-do with one pure scalar expression. It emits unordered `hlfir.elemental`; using it for impure expressions would change evaluation semantics.

Runtime lowering is the fallback but is more complex and harder to optimize. It must correctly initialize deallocated descriptors, missing character lengths, heap allocation, and cleanup ownership.

Cleanup timing is delicate. `AsElementalStrategy::pushValue` pops the statement context before `hlfir.yield_element` and erases a final `hlfir.destroy` for yielded expression values. Changes in HLFIR cleanup generation could break this targeted workaround.

The file has explicit TODO/fatal paths for parametrized derived type constructors without type-spec support in the missing-length case and for inconsistent inline-loop usage.

## Test/Build Signals

Build signals include successful template instantiation for all specific evaluate types through `FOR_EACH_SPECIFIC_TYPE`, plus successful linkage against HLFIR, FIR builder, runtime array-constructor, and expression conversion APIs.

Behavioral tests should inspect generated HLFIR/FIR for simple scalar constructors, constructors with constant and dynamic extents, implied-do constructors, pure single-implied-do elemental cases, array-valued elements, character constructors with explicit and inferred lengths, derived-type constructors, constructors in `where` masked expressions, and cleanup generation. Regression signals include unexpected runtime fallback, missing `hlfir.exactly_once`, duplicated side effects, leaked/destroyed-too-early `hlfir.expr` values, or incorrect temporary extents/lengths.
