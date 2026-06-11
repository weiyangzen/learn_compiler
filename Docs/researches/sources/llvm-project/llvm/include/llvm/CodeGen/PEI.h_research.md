# Research: sources/llvm-project/llvm/include/llvm/CodeGen/PEI.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/PEI.h`
- Purpose: declares the new-PM prolog/epilog inserter pass.
- Important symbols: `PrologEpilogInserterPass::run`.
- Dependencies: `MachinePassManager.h`.
- Integration role: backend pass that inserts frame setup/teardown and resolves abstract frame references.
- Risks: none visible beyond pipeline sensitivity.
- Study notes: see `Passes.h` for legacy counterpart and placement in the broader codegen pipeline.
