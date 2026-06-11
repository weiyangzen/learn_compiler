# Research: sources/llvm-project/clang/test/CIR/CodeGen/module-asm.c

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/module-asm.c`
- Purpose: checks module-scope inline assembly collection in CIR.
- Important symbols/configuration: two top-level `__asm` statements should appear as `cir.module_asm = [".globl bar", ".globl foo"]`.
- Dependencies/integration: module-level metadata path from frontend asm declarations into CIR.
- Risks/study notes: ordering matters; this is effectively a serialization test for accumulated module asm strings.
