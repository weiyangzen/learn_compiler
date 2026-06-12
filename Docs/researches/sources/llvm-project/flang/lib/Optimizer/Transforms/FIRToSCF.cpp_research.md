# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/FIRToSCF.cpp

## Purpose
`FIRToSCF.cpp` lowers FIR structured control-flow operations to MLIR SCF operations. It converts `fir.do_loop` to `scf.for` or optionally `scf.parallel`, `fir.iter_while` to `scf.while`, and `fir.if` to `scf.if`.

## Important APIs/Data Structures
- `FIRToSCFPass` is the generated pass from `FIRToSCFPassBase`.
- `DoLoopConversion`, `IterWhileConversion`, and `IfConversion` are rewrite patterns.
- `populateFIRToSCFRewrites` exposes the pattern set to other users.
- `copyBlockAndTransformResult` moves FIR if-region operations and replaces `fir.result` with `scf.yield`.

## Control Flow
`DoLoopConversion` computes an SCF trip count from inclusive FIR bounds, creates a canonical zero-based SCF loop, moves the FIR loop body into the SCF body, reconstructs the original induction value as `low + canonical_iv * step`, and yields final values/iter args as needed. If a FIR loop is unordered and the pass option allows it, it creates `scf.parallel`; otherwise it creates `scf.for`. `IterWhileConversion` builds an `scf.while` carrying induction, early-exit state, and iter args, emits signed-step bound checks in the before region, moves the FIR body to the after region, increments induction, and yields updated values. `IfConversion` creates `scf.if`, moves then/else blocks, transforms `fir.result`, copies attributes, and replaces the original op.

## Dependencies
The file depends on FIR dialect control-flow ops, MLIR SCF dialect, arithmetic ops used by rewrites, and `walkAndApplyPatterns` from MLIR transforms.

## Integration Points
The pass provides a structured lowering alternative to CFG conversion. It runs on an operation containing FIR control flow and uses walk-based pattern application instead of dialect conversion legality. Loop annotations and attributes are preserved on the new SCF operations.

## Risks
The FIR-to-SCF loop conversion assumes `scf.for` positive-step semantics can be represented through a canonical trip-count loop even when the original FIR step may be negative. Final-value handling depends on the first `fir.result` operand convention. The `scf.parallel` path must remain compatible with iter args and unordered loop semantics. Moving blocks directly requires terminators and region args to match SCF expectations.

## Test/Build Signals
Tests should cover positive and negative steps, final-value loops, iter-arg loops, unordered-loop parallel conversion, iter-while early exit, if results with and without else regions, and attribute/annotation preservation. Build signals are successful pattern application and MLIR verifier acceptance of generated SCF regions.
