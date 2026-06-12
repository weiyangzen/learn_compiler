# Research: sources/llvm-project/bolt/lib/Passes/StackAllocationAnalysis.cpp

## Purpose
This file implements `StackAllocationAnalysis`, a forward data-flow analysis that tracks stack allocation expressions such as pushes, frame-pointer-to-stack-pointer restores, and stack-pointer definitions. Its results identify stack allocations that are still live and kill allocations when later stack deallocation overtakes them.

## Important APIs and Data Structures
The analysis exposes `preflight`, starting-state hooks, `doConfluence`, `doConfluenceWithLP`, `doKill`, and `computeNext`. The tracked universe is `Expressions`, indexed by `ExprToIdx` and represented in transfer states as `BitVector`s inherited from the instruction data-flow framework. It uses `StackPointerTracking` (`SPT`) to compare stack-pointer offsets at allocation and deallocation points.

## Control Flow
`preflight` scans every instruction and records pushes, moves from frame pointer to stack pointer, and any instruction that defines the stack pointer. All starting states are empty, and confluence is union, so the analysis accumulates allocations reaching a program point from any predecessor.

`computeNext` first handles pops as deallocations, then pushes as generated allocations. It special-cases `SP = FP` and `leave`, comparing tracked SP and FP offsets to decide whether the instruction deallocates or allocates stack space. For other stack-pointer definitions, it evaluates the target stack-offset expression and compares old and new SP offsets. `doKill` removes tracked expressions whose stack offsets are below the current deallocation boundary. `doConfluenceWithLP` additionally kills GNU args-size allocations across landing-pad edges for invokes.

## Dependencies
The file depends on `StackAllocationAnalysis.h`, `StackPointerTracking.h`, `BinaryFunction`, target instruction semantics via `BC.MIB`, instruction descriptors through `BC.MII`, and register metadata through `BC.MRI`.

## Integration Points
The analysis is intended to be consumed by stack-frame cleanup or frame optimization passes that need to know which stack allocations reach a point. It integrates with landing-pad-aware data-flow by overriding `doConfluenceWithLP` and with generic instruction data-flow by implementing expression indexing and transfer functions.

## Risks
Correctness depends on `StackPointerTracking` producing precise offsets. If offsets are `SUPERPOSITION` or `EMPTY`, the analysis conservatively keeps expressions, which avoids unsafe deletion but can miss optimization opportunities. Target-specific stack expression evaluation must recognize all relevant stack-pointer updates; unknown updates also reduce precision. The code assumes comparisons of SP offsets encode allocation direction consistently.

## Test and Build Signals
Build signals are successful linkage with stack data-flow headers and target builder helpers. Runtime debug output under `DEBUG_TYPE "saa"` shows killed instructions and stack offsets. Tests should cover push/pop pairs, `leave`, frame-pointer stack restores, arithmetic stack adjustments, unknown stack-pointer definitions, landing-pad invoke GNU arg cleanup, and paths with imprecise stack pointer states.
