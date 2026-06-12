# Research: sources/llvm-project/bolt/include/bolt/Passes/DataflowAnalysis.h

## Purpose
Defines BOLT's generic dataflow-analysis framework over `BinaryFunction` code. It introduces `ProgramPoint` for basic-block or instruction locations, generic state printers, the CRTP `DataflowAnalysis` engine, and instruction-expression helpers used by multiple register, stack, liveness, dominator, and reaching analyses.

## Important APIs/Data Structures
`ProgramPoint` stores either a `BinaryBasicBlock *` or `MCInst *` and provides first/last point helpers. `DataflowAnalysis<Derived, StateTy, Backward, StatePrinterTy>` owns `StateAtBBEntry`, `PrevPoint`, annotation allocation, and the worklist iteration hooks expected from `Derived`. `ExprIterator` and instruction-expression analysis support map bit-vector positions back to tracked `MCInst` expressions.

## Control Flow
A derived analysis implements `preflight`, starting-state factories, confluence, `computeNext`, and `getAnnotationName`. `run()` initializes per-block/per-point states, walks successors or predecessors depending on direction, updates instruction states until convergence, and writes results as MC annotations for later lookup.

## Dependencies
The framework depends on BOLT core CFG types, `MCPlusBuilder` annotation APIs, LLVM `BitVector`, `DenseMap`, `PostOrderIterator`, and `raw_ostream`. It delegates instruction semantics entirely to derived analyses and `BinaryContext` helpers.

## Integration Points
It is the common substrate for `DominatorAnalysis`, `LivenessAnalysis`, `ReachingDefOrUse`, `ReachingInsns`, stack analyses, and manager caching through `DataflowInfoManager`. Consumers query states by `ProgramPoint`, instruction, or previous point instead of maintaining their own CFG propagation.

## Risks
The header explicitly warns that badly formulated equations may not converge. Pointer-valued `ProgramPoint` ordering/hashing assumes stable instruction and block storage, and stale MC annotations or invalidated CFG changes can make cached states misleading unless invalidation is performed.

## Test/Build Signals
Build coverage comes from template instantiation in concrete analyses. Runtime signals are convergence without assertion failures, correct annotation names in debug dumps, and downstream passes producing expected liveness, dominance, reaching, or stack decisions after CFG changes.
