# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/WinCFGuard.h

Source group: `group-006273-988da98cce3d`
Grouped report: `Docs/researches/groups/group-006273-988da98cce3d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/WinCFGuard.h`
- Purpose: declares the Windows CFG metadata emitter.
- Important symbols: state is `Asm`, collected `LongjmpTargets`, and helper `lookupImpSymbol`; lifecycle hooks are `endModule` and `endFunction`.
- Dependencies/configuration: inherits from `AsmPrinterHandler`; COFF-specific behavior is hidden in the implementation.
- Integration role: separate AsmPrinter handler for CFG metadata so it can collect per-function info and emit once at module end.
- Risks/study notes: header is intentionally small; almost all policy is implementation-side, especially the escape analysis and section emission rules.
