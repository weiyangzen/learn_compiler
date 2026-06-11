# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/AIXException.cpp

Source group: `group-006268-2def6c5f0b20`
Grouped report: `Docs/researches/groups/group-006268-2def6c5f0b20_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/AIXException.cpp`
Implements AIX-specific exception/unwind table emission in the asm printer, notably `emitExceptionInfoTable` for the “compat unwind section” and `endFunction` to emit LSDA/personality references when `ShouldEmitEHBlock` allows it. Dependencies are `DwarfException`, XCOFF sections, `AsmPrinter`, and `TargetLoweringObjectFileXCOFF`; integration is target-specific unwind metadata emission after function codegen. Risks/study notes: layout is pointer-size sensitive, function-sections mode creates per-function csects for GC friendliness, and comments note fallback/dummy EH-table emission happens elsewhere when this path is suppressed.
