# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/GIMatchTableExecutor.cpp

Source group: `group-006279-618b9a68a397`
Grouped report: `Docs/researches/groups/group-006279-618b9a68a397_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/GIMatchTableExecutor.cpp`
- Purpose: utility logic for generated match-table execution, especially immediate matching, simple address-shape checks, and safety heuristics for folding/moving instructions.
- Important symbols: `GIMatchTableExecutor::MatcherState`, `isOperandImmEqual`, `isBaseWithConstantOffset`, `isObviouslySafeToFold`.
- Dependencies/configuration: uses `getIConstantVRegValWithLookThrough`, `getIConstantSplatVal`, raw `MachineInstr`/`MachineOperand` inspection, `TargetOpcode::G_PTR_ADD`/`G_CONSTANT`, and `instructionsWithoutDebug` to scan nearby instructions.
- Integration role: shared support layer for matcher-generated code and combine/select machinery that needs cheap semantic predicates without rebuilding full analyses.
- Risks/study notes: `isObviouslySafeToFold` is heuristic, not a full motion proof; same-block simple loads are only considered foldable if non-atomic/non-volatile, have memoperands, and there are at most 20 intervening non-debug instructions with no fold barrier; `isBaseWithConstantOffset` checks only a literal `G_PTR_ADD(base, G_CONSTANT)` shape and does not recurse through copies or more complex address forms.
