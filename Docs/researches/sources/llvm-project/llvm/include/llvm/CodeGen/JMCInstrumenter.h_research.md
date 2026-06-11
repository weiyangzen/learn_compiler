# Research: sources/llvm-project/llvm/include/llvm/CodeGen/JMCInstrumenter.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/JMCInstrumenter.h`
- Purpose: declares a required module pass `JMCInstrumenterPass`.
- Important symbols: `run(Module &, ModuleAnalysisManager &)`.
- Dependencies: new-PM module infrastructure.
- Integration role: instrumentation pass at module scope; the header gives no further semantics beyond the name.
- Risks/invariants: none visible.
- Study notes: implementation is required to understand what “JMC” inserts or preserves.
