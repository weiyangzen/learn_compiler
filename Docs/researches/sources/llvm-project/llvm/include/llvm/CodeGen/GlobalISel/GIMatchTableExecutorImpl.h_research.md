# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/GIMatchTableExecutorImpl.h

Source group: `group-006171-92f6434b9da3`
Grouped report: `Docs/researches/groups/group-006171-92f6434b9da3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/GIMatchTableExecutorImpl.h`
- Purpose: header-only implementation of `GIMatchTableExecutor::executeMatchTable`, the bytecode interpreter that drives GlobalISel pattern matching and rule application.
- Important symbols/configuration: templated on target executor/predicate/renderer types; maintains `MatcherState`, `CurrentIdx`, `OnFailResumeAt`, `OutMIs`, delayed `initializeBuilder()`, `handleReject()`, `propagateFlags()`, and byte readers (`readULEB`, `readS8`, `readU16/U32/U64`).
- Dependencies: tightly coupled to `MachineIRBuilder`, `MachineRegisterInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, `RegisterBankInfo`, `GISelChangeObserver`, and `ExecInfo` tables (`TypeObjects`, `FeatureBitsets`, `TypeIDMap`, complex predicates, custom renderers).
- Integration role: executes both `GIM_*` match opcodes and `GIR_*` rewrite opcodes, so it is the core runtime behind generated GlobalISel match tables used by selectors/combiners/legalizers.
- Risks: correctness depends on bytecode/table well-formedness and state invariants; many operations assume prior `State.MIs[...]` initialization and valid operand kinds; control flow is stateful (`try`/resume stack, switch jump tables), making debugging and extension error-prone.
- Study notes: read this as a VM with two phases interleaved: predicate checks (`GIM_*`) and mutation/build actions (`GIR_*`); observer callbacks and `propagateFlags()` are important for downstream analyses and correctness after rewrites.
