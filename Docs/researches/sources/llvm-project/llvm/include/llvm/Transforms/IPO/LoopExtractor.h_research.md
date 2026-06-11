# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/LoopExtractor.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/LoopExtractor.h`
- Purpose: bugpoint/debugging-oriented pass that extracts top-level loops into their own functions, except when a function contains only one loop.
- Important symbols: `LoopExtractorPass(unsigned NumLoops = ~0)`, `run`, `printPipeline`.
- Dependencies/integration: module pass wrapper around lower-level loop extraction.
- Risks/study notes: intended for reduction/debugging, not normal optimization; `NumLoops` bounds extraction count, which is useful for reproducer shrinking.
