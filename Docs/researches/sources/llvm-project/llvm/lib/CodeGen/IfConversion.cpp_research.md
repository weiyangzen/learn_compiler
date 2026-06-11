# Research: sources/llvm-project/llvm/lib/CodeGen/IfConversion.cpp

Source group: `group-006282-5df95cda3cf8`
Grouped report: `Docs/researches/groups/group-006282-5df95cda3cf8_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/IfConversion.cpp`
- Purpose: machine-level if-conversion pass that replaces branchy CFG patterns with predicated instructions to reduce control-flow overhead.
- Main symbols: `IfConverter` `MachineFunctionPass`, `BBInfo`, `IfcvtToken`, pattern validators `ValidSimple`/`ValidTriangle`/`ValidDiamond`/`ValidForkedDiamond`, feasibility helpers `AnalyzeBranches`, `ScanInstructions`, `FeasibilityAnalysis`, and rewrites `IfConvertSimple`, `IfConvertTriangle`, `IfConvertDiamond`, `IfConvertForkedDiamond`.
- Key configuration/statistics: many hidden toggles (`disable-ifcvt-*`, `ifcvt-limit`, `ifcvt-branch-fold`, function index filters) plus counters like `NumSimple`, `NumTriangle*`, `NumDiamonds`, `NumForkedDiamonds`, `NumIfConvBBs`, `NumDupBBs`, `NumUnpred`.
- Dependencies: uses `TargetInstrInfo`, `TargetLoweringBase`, `TargetRegisterInfo`, `TargetSchedModel`, `MachineBranchProbabilityInfo`, `MachineBlockFrequencyInfo`, `ProfileSummaryInfo`, `MachineRegisterInfo`, and `LivePhysRegs`; post-regalloc mode opportunistically runs `BranchFolder` first.
- Analysis model: caches per-block branch analyzability, successor shape, predicability, predicate-clobbering, instruction counts, extra predication cost, and duplication constraints. Candidate tokens are sorted to prefer more complex/profitable shapes first.
- Rewrite mechanics: removes/rewrites terminal branches, predicates instructions with `TargetInstrInfo::PredicateInstruction`, sometimes duplicates blocks, merges blocks while preserving successor probabilities, recalculates liveness flags, and may intentionally leave some instructions unpredicated when later redefinitions make speculation profitable.
- Special handling: understands already-predicated blocks, reversable branch conditions, common prefixes/suffixes between diamond arms, convergent/non-duplicable instructions, `INLINEASM_BR` successor updates, and minsize-specific byte accounting.
- Integration role: core target-driven machine CFG simplifier before/after regalloc depending on SSA state; heavily reliant on target hooks like `isProfitableToIfCvt`, `isPredicable`, `ClobbersPredicate`, `SubsumesPredicate`, and branch analysis/reversal.
- Risks: logic is shape-sensitive and stateful; incorrect branch analyzability or predicate-clobber modeling would miscompile. The pass also explicitly notes several liveness/live-in maintenance gaps with `FIXME`, so surrounding infrastructure must tolerate that.
