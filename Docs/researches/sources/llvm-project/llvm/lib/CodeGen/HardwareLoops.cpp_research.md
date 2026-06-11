# Research: sources/llvm-project/llvm/lib/CodeGen/HardwareLoops.cpp

Source group: `group-006282-5df95cda3cf8`
Grouped report: `Docs/researches/groups/group-006282-5df95cda3cf8_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/HardwareLoops.cpp`
- Purpose: target-independent transformation that replaces suitable loop control with hardware-loop intrinsics such as `set_loop_iterations`, `test_set_loop_iterations`, `loop_decrement`, and `loop_decrement_reg`.
- Main symbols: `HardwareLoopsImpl::run`, `TryConvertLoop`, helper class `HardwareLoop` with `InitLoopCount`, `InsertIterationSetup`, `InsertLoopDec`, `InsertLoopRegDec`, `InsertPHICounter`, and `UpdateBranch`; legacy and new-PM pass wrappers are both present.
- Key configuration: hidden flags `force-hardware-loops`, `force-hardware-loop-phi`, `force-nested-hardware-loop`, `hardware-loop-decrement`, `hardware-loop-counter-bitwidth`, and `force-hardware-loop-guard` override target profitability and shape decisions through `HardwareLoopOptions`.
- Dependencies: relies on `LoopInfo`, `ScalarEvolution`, `DominatorTree`, `AssumptionCache`, `TargetTransformInfo`, optional `TargetLibraryInfo`, `OptimizationRemarkEmitter`, and loop utilities like `InsertPreheaderForLoop`, `DeleteDeadPHIs`, `RecursivelyDeleteTriviallyDeadInstructions`, and `SCEVExpander`.
- Decision flow: walks outermost loops recursively, rejects loops that cannot be analyzed or that `TTI.isHardwareLoopProfitable` says are unprofitable, then validates `HardwareLoopInfo::isHardwareLoopCandidate` before rewriting.
- Rewrite mechanics: expands exit-count SCEV, possibly zero-extends to target counter type, optionally converts loop-entry guarding branch into `test_*` setup form, injects decrement intrinsic in the latch/exit path, optionally materializes a PHI-carried remaining-count register, and rewires the exit branch to the new decrement result.
- Integration role: this is late-enough IR loop shaping for targets with dedicated loop hardware but still delegates profitability and legality details to target hooks and `HardwareLoopInfo`.
- Risks: nested-loop support is intentionally constrained; guard-form generation depends on exact CFG shape and safe SCEV expansion points; conversion can fail after profitability if preheaders or candidate conditions cannot be established.
