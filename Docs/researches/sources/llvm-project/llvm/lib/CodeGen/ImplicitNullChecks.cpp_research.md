# Research: sources/llvm-project/llvm/lib/CodeGen/ImplicitNullChecks.cpp

Source group: `group-006282-5df95cda3cf8`
Grouped report: `Docs/researches/groups/group-006282-5df95cda3cf8_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/ImplicitNullChecks.cpp`
- Purpose: machine pass that converts explicit null-pointer checks into `FAULTING_OP` pseudo-instructions whose fault maps branch to the null handler on page fault.
- Main symbols: `ImplicitNullChecks`, `NullCheck`, `analyzeBlockForNullChecks`, `isSuitableMemoryOp`, `canHoistInst`, `computeDependence`, `canReorder`, `insertFaultingInstr`, and `rewriteNullChecks`.
- Key configuration: hidden `imp-null-check-page-size` bounds acceptable faulting offsets around null, and `imp-null-max-insts-to-consider` limits the quadratic search window in the non-null successor.
- Dependencies: requires `AAResultsWrapperPass`, uses `AliasAnalysis`, `MemoryLocation`, `FaultMaps`, `TargetInstrInfo` address-mode/branch-predicate helpers, `TargetRegisterInfo`, `MachineFrameInfo`, and `PseudoSourceValue`.
- Detection strategy: only considers branches annotated with `MD_make_implicit`; requires `analyzeBranchPredicate` to prove a compare-against-zero on a register, single-use condition defs if present, and a non-null successor with a single predecessor.
- Suitability/hoisting rules: candidate memory op must be non-predicable load/store/load-store with basic addressing mode, sane displacement within one page, base/scaled register tracking tied back to the checked pointer or foldable constants, and no aliasing with intervening memory ops. At most one non-memory dependence may be hoisted, and it must not clobber null-handler live-ins.
- Rewrite mechanics: removes the explicit conditional branch, optionally hoists one dependency into the check block, emits `TargetOpcode::FAULTING_OP` carrying fault kind, handler block, original opcode, operands, and memrefs, updates live-ins for moved defs, erases the original check/memory op, and inserts an unconditional branch to the non-null successor.
- Integration role: relies on runtime/.fault_maps support and target backend lowering of `FAULTING_OP`; this is a low-level CFG/codegen optimization for managed or fault-driven null-check schemes.
- Risks: very conservative legality constraints mean many checks are skipped; correctness depends on page-size assumption, alias analysis precision, and `preservesZeroValueInReg` accurately stopping searches when the pointer value changes.
