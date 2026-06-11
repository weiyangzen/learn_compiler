# Research: sources/llvm-project/clang/test/CodeGen/X86/amx_fp8_errors.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amx_fp8_errors.c`
- Purpose/config: Diagnostic test for AMX FP8 tile builtins under `+amx-tile +amx-fp8`, validating distinct-tile requirements for all four FP8 dot-product operations.
- Integration/risks/study notes: Small but important guard that semantic validation extends to newly added FP8 instructions. It does not test range errors, only aliasing constraints.
