# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/WinCFGuard.cpp

Source group: `group-006273-988da98cce3d`
Grouped report: `Docs/researches/groups/group-006273-988da98cce3d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/WinCFGuard.cpp`
- Purpose: emits Windows Control Flow Guard metadata sections for indirect-call targets, imported indirect-call targets, and longjmp continuation targets.
- Important symbols: `endFunction` accumulates per-function `LongjmpTargets`; `isPossibleIndirectCallTarget` recursively inspects uses of functions/aliases/constants to conservatively detect address escapes; `lookupImpSymbol` finds `__imp_` companions; `endModule` emits `.gfids`, `.giats`, and `.gljmp` COFF symbol-index sections.
- Dependencies/configuration: depends on `MachineFunction` longjmp target tracking, COFF object-file sections from `MCObjectFileInfo`, `AsmPrinter` symbol lookup, DLL import storage class, aliases, and special-case handling for ARM64EC exit thunks / `llvm.arm64ec.symbolmap`.
- Integration role: module-finalization pass in AsmPrinter that packages CFG-relevant metadata for the PE/COFF toolchain and loader/runtime enforcement.
- Risks/study notes: the indirect-target analysis is intentionally conservative and can over-approximate; alias/import handling is subtle, especially where MSVC behavior differs. Section contents are symbol indices, not raw addresses.
