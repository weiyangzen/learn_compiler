# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/SimplifyFIROperations.cpp

## Purpose

This file implements a pass that rewrites selected high-level FIR operations into simpler FIR operations, runtime calls, and loop forms. It currently simplifies box contiguity and element-count inquiries and lowers `fir.do_concurrent` into ordinary unordered `fir.do_loop` nests.

## Important APIs and data structures

The pass is `SimplifyFIROperationsPass`, derived from `fir::impl::SimplifyFIROperationsBase`.

`ConversionBase<Op>` stores `fir::SimplifyFIROperationsOptions` for rewrite patterns. It is specialized as `IsContiguousBoxCoversion` for `fir::IsContiguousBoxOp` and `BoxTotalElementsConversion` for `fir::BoxTotalElementsOp`.

`DoConcurrentConversion` rewrites `fir::DoConcurrentOp`. It contains `findLocalizer` for resolving `fir::LocalitySpecifierOp` symbols.

The exported API `fir::populateSimplifyFIROperationsPatterns` inserts all patterns.

## Control flow

`runOnOperation` builds patterns using the `preferInlineImplementation` option, disables greedy region simplification, and applies patterns over the module.

`IsContiguousBoxCoversion` can inline a rank-one or innermost-dimension contiguity test by comparing box element size with byte stride or checking zero extent. Other cases call `fir::runtime::genIsContiguous` or `genIsContiguousUpTo`, then convert the result to the operation result type.

`BoxTotalElementsConversion` currently always uses `fir::runtime::genSize`; inline implementation is disabled by a hardcoded false condition and the inline path remains TODO.

`DoConcurrentConversion` assumes wrapper and loop regions each have one block. It materializes local variables by resolving localizer symbols, allocating local storage, cloning init/copy/dealloc regions, and replacing local block arguments. It replaces reduction block arguments with reduction variables, moves wrapper prelude operations outside the wrapper, creates nested unordered `fir.do_loop` operations for each induction variable, inlines the original loop body into the innermost loop, removes obsolete block arguments, and erases the `fir.do_concurrent`.

## Dependencies

The file depends on FIR builder utilities, runtime inquiry builders, FIR operations, MLIR IR mapping, pass infrastructure, and greedy pattern rewriting. Runtime inquiry generation supplies the fallback implementations for box inquiries.

## Integration points

This pass is part of the FIR simplification pipeline and prepares high-level operations for later canonicalization, control-flow lowering, and runtime lowering. The pattern population API allows reuse by tests or composed pipelines.

`fir.do_concurrent` lowering also interacts with FIR alloca placement by moving allocas to the function's alloca block through `FirOpBuilder::getAllocaBlock`.

## Risks

The contiguity inline path only covers simple rank-one or innermost cases. More complex arrays fall back to runtime calls. `BoxTotalElementsOp` has an unimplemented inline path.

`DoConcurrentConversion` relies on structural assumptions: single-block regions, expected terminator type, available localizer symbols, and simple localizer regions. Stack allocation for local variables inside loop iterations is a TODO area and may affect memory usage. Moving wrapper operations must preserve dominance and region boundaries.

## Test and build signals

Tests should cover inline and runtime contiguity lowering, size inquiry runtime calls, `do concurrent` with multiple induction variables, locality specifiers including local-init and dealloc regions, reduction operands, and alloca movement. Build signals include pass options from `Passes.h.inc` and runtime inquiry builder availability.
