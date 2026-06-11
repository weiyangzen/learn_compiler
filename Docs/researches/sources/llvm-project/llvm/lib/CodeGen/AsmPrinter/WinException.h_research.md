# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/WinException.h

Source group: `group-006273-988da98cce3d`
Grouped report: `Docs/researches/groups/group-006273-988da98cce3d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/WinException.h`
- Purpose: declares the Windows exception-handling emitter built on `EHStreamer`.
- Important symbols: per-function flags `shouldEmitPersonality`, `shouldEmitLSDA`, `shouldEmitMoves`; target-mode flags `useImageRel32`, `isAArch64`, `isThumb`; funclet state `CurrentFuncletEntry`/`CurrentFuncletTextSection`; module-level `EHContTargets`; numerous private helpers for Windows-specific table construction and offset encoding.
- Dependencies/configuration: depends on `WinEHFuncInfo`, `MachineFunction`, `MCExpr`, `MCSection`, and inherited `EHStreamer` interfaces.
- Integration role: central declaration point for Windows EH behavior spanning both assembly-time unwind directives and xdata/LSDA payload generation.
- Risks/study notes: public surface is mostly lifecycle hooks, but private helper count signals high internal complexity; subclass users must respect funclet sequencing (`beginFunclet`/`endFunclet`) and the distinction between CFI-based and non-CFI Windows EH.
