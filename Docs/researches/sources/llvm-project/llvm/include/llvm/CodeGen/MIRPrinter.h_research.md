# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MIRPrinter.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MIRPrinter.h`
- Purpose: public MIR printer interface for modules and machine functions, with new-PM prep/print passes and successor-guessing utility.
- Important API: `PrintMIRPreparePass`, `PrintMIRPass`, overloaded `printMIR` for module/MMI/FAM contexts, and `guessSuccessors`.
- Dependencies/integration: companion to MIR parser/formatter/YAML mapping; supports both legacy `MachineModuleInfo` and new-PM `FunctionAnalysisManager`.
- Risks/study notes: `guessSuccessors` is heuristic by design and can miss cases like jump tables; serialization fidelity depends on explicit successor printing when guesses are insufficient.
