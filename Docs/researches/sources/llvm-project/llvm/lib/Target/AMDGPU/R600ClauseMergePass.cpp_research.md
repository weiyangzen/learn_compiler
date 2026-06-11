# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600ClauseMergePass.cpp

Source group: `group-006452-d370a8f1b00d`
Grouped report: `Docs/researches/groups/group-006452-d370a8f1b00d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600ClauseMergePass.cpp`
- Purpose: merges adjacent R600 ALU clause markers (`CF_ALU`, `CF_ALU_PUSH_BEFORE`) after conservative clause marking.
- Important symbols: `isCFAlu`, `getCFAluSize`, `isCFAluEnabled`, `cleanPotentialDisabledCFAlu`, `mergeIfPossible`, `runOnMachineFunction`.
- Dependencies: `R600InstrInfo` operand-name lookup (`OpName::COUNT`, `Enabled`, KCACHE fields), subtarget max-ALU-per-clause limit, LLVM machine pass framework.
- Integration role: optimization/cleanup pass between clause marking and later finalization, reducing redundant control-flow ALU clause boundaries when KCache and instruction-count constraints allow.
- Risks/study notes: merge legality is tied to KCache bank/line compatibility and clause size; disabled markers produced by if-conversion are special-cased; `CF_ALU_PUSH_BEFORE` is intentionally not merged into earlier clauses.
