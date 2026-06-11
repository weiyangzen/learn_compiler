# Research: sources/llvm-project/llvm/lib/DWARFCFIChecker/DWARFCFIState.cpp

Source group: `group-006317-9a99b4ec9f5b`
Grouped report: `Docs/researches/groups/group-006317-9a99b4ec9f5b_research.md`

## `sources/llvm-project/llvm/lib/DWARFCFIChecker/DWARFCFIState.cpp`
- Purpose: maintains a current `dwarf::UnwindRow` by converting one `MCCFIInstruction` at a time into a single-instruction `dwarf::CFIProgram` and applying `parseRows`.
- Important symbols/config: `getCurrentUnwindRow`, `update`, and `convert`; `convert` maps many `MCCFIInstruction::Operation` variants onto DWARF CFA opcodes and issues warnings for unsupported ones.
- Dependencies/integration: uses DWARF low-level parsing, `MCContext` diagnostics, target triple arch selection for `CFIProgram`, and feeds the higher-level checker.
- Risks/study notes: `.cfi_remember_state`/`.cfi_restore_state`, DWARF expressions, and several LLVM-specific vector/register directives are intentionally unsupported. Relative operations depend on existing initiated CFA state and assert otherwise.
