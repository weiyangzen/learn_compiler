# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/MSF/MSFCommon.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/MSF/MSFCommon.h`
Purpose: provides the core MSF on-disk constants, layout structs, and block math. Important symbols: `Magic`, `SuperBlock`, `MSFLayout`, `MSFStreamLayout`, FPM helpers (`getFpmStreamLayout`, `getNumFpmIntervals`), block-size validation, max-file-size calculations, and block/offset conversion helpers. Dependencies/integration: shared across MSF readers, writers, and stream abstractions; `validateSuperBlock` is ABI-declared here. Risks/study notes: many higher layers assume these formulas are exact; FPM interval math and reserved-block conventions are easy places for off-by-one or overflow errors.
