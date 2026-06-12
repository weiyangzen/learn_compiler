# Research: sources/llvm-project/flang/lib/Optimizer/Builder/DoLoopHelper.cpp

## Purpose
`DoLoopHelper.cpp` implements a small loop-generation helper for emitting `fir.do_loop` operations around a caller-provided body generator. It normalizes loop bounds and step values to MLIR index type and manages insertion point save/restore while the caller emits loop body IR.

## Important APIs and Data Structures
- `fir::factory::DoLoopHelper::createLoop(lb, ub, step, bodyGenerator)` creates a loop over explicit lower bound, upper bound, and step.
- `createLoop(lb, ub, bodyGenerator)` defaults the step to one in index type.
- `createLoop(count, bodyGenerator)` creates a zero-based loop from `0` to `count - 1`.
- `BodyGenerator` is the callback shape used by callers to emit body operations with the builder and induction variable.
- The main emitted operation is `fir::DoLoopOp`.

## Control Flow
- The explicit-bound overload converts `lb`, `ub`, and `step` to index type, creates `fir::DoLoopOp`, saves the current insertion point, moves insertion to the loop body start, calls `bodyGenerator(builder, inductionVar)`, restores the original insertion point, and returns the loop op.
- The two-argument bound overload creates a constant index step of one and delegates to the explicit-step overload.
- The count overload creates index zero, creates a one value of the count's original type, computes `count - 1`, and delegates to the explicit-step overload.

## Dependencies
- Includes `flang/Optimizer/Builder/DoLoopHelper.h`.
- Requires `FirOpBuilder` utilities such as `convertToIndexType`, `createIntegerConstant`, `getIndexType`, insertion point save/restore, and insertion point placement.
- Uses MLIR arithmetic `arith::SubIOp` for the count-based upper bound.
- Emits FIR `fir::DoLoopOp`.

## Integration Points
- `Character.cpp` uses this helper for blank padding and concatenation element-copy loops.
- HLFIR/FIR builder code elsewhere emits loops directly when it needs reductions, unordered flags, OpenMP worksharing, or more customized loop attributes; this helper covers the simple callback case.
- The callback receives the induction variable after conversion to index type, so body code should not assume the original bound types.

## Risks
- The count overload computes `count - 1`; if `count` is zero, the upper bound is negative or wraps depending on type semantics, relying on `fir.do_loop` not to iterate when `ub < lb`.
- `step` must be non-null and is asserted, but no runtime guard prevents zero or negative steps.
- The callback is responsible for emitting a well-formed loop body; this helper does not insert terminators beyond what `fir::DoLoopOp` creation supplies.
- Insertion point management assumes the body generator does not intentionally leave the builder in a different region that must survive after the call.

## Test and Build Signals
- FIR generation tests should check that loops created through users of this helper have index-typed bounds and expected body placement.
- Character padding/concatenation tests indirectly exercise this helper.
- Assertion failures around null steps or malformed loop bodies would indicate misuse by caller code rather than standalone failures in this file.
