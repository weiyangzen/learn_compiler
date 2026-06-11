# Research: sources/llvm-project/llvm/include/llvm/LinkAllPasses.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/LinkAllPasses.h`
Purpose: same force-link pattern as `LinkAllIR.h`, but for analysis/transform/codegen passes and related registries. Important symbol: anonymous-namespace `ForcePassLinking` constructor that references many `create*Pass()` entry points, `ScalarEvolutionWrapperPass`, CFG viewing, alias analysis, statistics, and Valgrind hooks. Dependencies: large cross-section of analysis, transforms, codegen, and support headers. Integration role: ensures legacy pass constructors/registrations are kept in static builds for tools like `opt` and `bugpoint`. Risks/study notes: this is intentionally link-heavy and version-sensitive; pass list is manual, so omissions/additions require maintenance when pass inventories change.
