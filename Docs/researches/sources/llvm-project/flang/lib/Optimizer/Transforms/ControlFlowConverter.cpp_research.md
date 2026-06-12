# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/ControlFlowConverter.cpp

## Purpose
`ControlFlowConverter.cpp` lowers structured FIR control-flow operations to block-level MLIR `cf` operations. It converts `fir.do_loop`, `fir.if`, `fir.iter_while`, and `fir.result` away when FIR structured control flow cannot or should not be represented by affine/SCF.

## Important APIs/Data Structures
- `CfgConversion` is the generated pass from `CFGConversionBase`.
- `CfgLoopConv`, `CfgIfConv`, and `CfgIterWhileConv` are rewrite patterns.
- `populateCfgConversionRewrites` exposes these patterns for other passes.
- Pass options include `forceLoopToExecuteOnce` and `setNSW`.

## Control Flow
`CfgLoopConv` splits the containing block, inlines loop body blocks into the parent region, computes a signed iteration count from inclusive FIR bounds, branches to a condition block carrying induction, iter operands, and remaining iterations, and creates a backedge branch with incremented induction. `CfgIfConv` splits out continuation blocks, inlines then/else regions, replaces `fir.result` terminators with branches, and emits `cf.cond_br` with optional branch weights. `CfgIterWhileConv` similarly inlines the loop body, carries induction and early-exit state through blocks, and emits signed-step bound checks plus the early-exit condition.

## Dependencies
The file depends on FIR loop/if/result operations, MLIR `cf`, `func`, `arith`, and affine dialects, block splitting/inlining from pattern rewriting, and FIR pass options generated from `Passes.h.inc`.

## Integration Points
The pass marks `fir.result`, `fir.do_loop`, `fir.if`, and `fir.iter_while` illegal and applies partial conversion. It is an alternative structured-control lowering path from FIR to primitive CFG, while `FIRToSCF.cpp` lowers similar constructs to SCF. Loop annotations are copied to the loop backedge branch.

## Risks
The iteration-count formula assumes valid FIR loop semantics and signed index arithmetic; `setNSW` changes overflow flags on induction updates. Block surgery is delicate: terminator operands, final-value behavior, and result replacement must remain consistent. `forceLoopToExecuteOnce` can intentionally change zero-trip behavior for callers that request it.

## Test/Build Signals
Tests should verify loops with and without final values, iter-while early exits, if results and branch weights, negative steps, loop annotations, and `setNSW` attributes. The main build signal is `applyPartialConversion` succeeding with all targeted FIR control-flow ops removed.
