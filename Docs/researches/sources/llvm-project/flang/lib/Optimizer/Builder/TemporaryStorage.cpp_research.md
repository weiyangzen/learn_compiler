# Research: sources/llvm-project/flang/lib/Optimizer/Builder/TemporaryStorage.cpp

## Purpose

`TemporaryStorage.cpp` implements builder-side temporary storage abstractions used by HLFIR lowering to save values, variables, addresses, vector-subscript shape information, and array elements for later replay.

## Important APIs and Data Structures

- `fir::factory::Counter` tracks push/fetch positions either as SSA arithmetic or through a temporary memory slot when the count must survive loops.
- `HomogeneousScalarStack` stores same-type scalar values in an inline FIR temporary array.
- `ArrayTemp` stores scalar values into an inline multidimensional temporary whose lower bounds match loop bounds.
- `SimpleCopy` creates an `hlfir.as_expr`/associate copy and later ends the association.
- `AnyValueStack` and `AnyVariableStack` use runtime temporary stacks for dynamically typed values and descriptors.
- `AnyVectorSubscriptStack` extends variable stacking with saved shape information, either in an SSA register or a descriptor-backed runtime stack.
- `AnyAddressStack` stores arbitrary addresses as integer pointer values and reconstructs raw pointers or `fir.boxproc` values on fetch.

## Control Flow

Inline storage constructors allocate stack or heap temporaries, create shapes, and wrap them in `hlfir.declare`. Push operations compute the next counter index, designate the element, and assign the scalar value; fetch operations designate the indexed element and use `hlfir::loadTrivialScalar`. Heap-backed inline storage frees its memref on destroy.

Runtime-backed storage constructors create value or descriptor stacks, choose a box type from the static value or variable type, and allocate a temporary return box. Push operations convert values or variables to boxes and call the runtime stack push helper. Fetch operations call runtime indexed access into the return box and convert the loaded result back to the requested static form. Vector-subscript shape storage either saves an invariant `fir.shape` directly or boxes shape dimensions in a descriptor. Address storage casts values through `intptr` and has special handling for `fir.boxproc`.

## Dependencies

The file depends on `TemporaryStorage.h`, `FIRBuilder.h`, `HLFIRTools.h`, runtime temporary-stack wrappers, `Todo.h`, and HLFIR ops. It also relies on FIR allocation/free, HLFIR declaration/designation/assignment/loading, and FIR box conversion helpers.

## Integration Points

This file is used by HLFIR lowering patterns that need to evaluate expressions once and replay them later, especially around loops, vector subscripts, elemental evaluation, and temporary array construction. It integrates inline FIR temporaries with runtime-managed stacks from `Runtime/TemporaryStack.cpp`.

## Risks

Derived types are deliberately rejected in inline scalar and array temps with `TODO`, so callers must choose runtime storage for non-intrinsic types. Counter mode must match whether values are pushed/fetched across loops; the SSA mode is not valid for loop-carried mutation. Runtime stacks require explicit destroy calls. Type reconstruction in `AnyValueStack`, `AnyVariableStack`, and `AnyAddressStack` depends on static type bookkeeping and can miscompile if stored and fetched forms diverge.

## Test and Build Signals

Build signals include successful compilation of HLFIR and runtime-stack dependencies. Test signals include lowering tests for inline scalar stacks, array temps with non-default lower bounds, heap-backed temporary destruction, runtime value/descriptor stacks, polymorphic or boxed variables, vector subscript shape preservation, address/procedure-pointer storage, and loop-spanning counters.
