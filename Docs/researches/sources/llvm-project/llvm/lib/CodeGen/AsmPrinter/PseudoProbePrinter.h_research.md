# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/PseudoProbePrinter.h

Source group: `group-006273-988da98cce3d`
Grouped report: `Docs/researches/groups/group-006273-988da98cce3d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/PseudoProbePrinter.h`
- Purpose: declares the lightweight pseudo-probe emission helper.
- Important symbols: state is just `Asm`, `NameGuidMap`, and debug-only `DescGuidSet`; public API is `emitPseudoProbe`.
- Dependencies/configuration: only forward-declares `AsmPrinter` and `DILocation`; uses `DenseMap`, and `DenseSet` in debug builds.
- Integration role: isolates pseudo-probe-specific caching and descriptor validation from the larger `AsmPrinter`.
- Risks/study notes: GUID cache keys are `StringRef`s, so referenced names must remain valid for the handler lifetime; header intentionally keeps the API minimal.
