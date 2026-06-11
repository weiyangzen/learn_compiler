# Research: sources/llvm-project/clang/test/CodeGen/X86/amx_inline_asm.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amx_inline_asm.c`
- Purpose/config: Similar inline-assembly preservation test for AMX BF16 instruction `tdpbf16ps` under `+amx-int8 +amx-bf16`.
- Integration/risks/study notes: Confirms the frontend accepts the AMX tile register names and preserves the exact asm template/clobber set into IR. Narrow scope, complementary to builtin/API tests.
