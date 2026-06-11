# Research: sources/llvm-project/clang/test/CodeGen/X86/amx_tf32_inline_asm.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amx_tf32_inline_asm.c`
- Purpose/config: Inline-asm preservation test for the `tmmultf32ps` mnemonic under `+amx-tf32`.
- Integration/risks/study notes: Confirms parsing and IR emission of TF32 AMX assembly with tile-register clobbers. This is formatter/parser coverage, not builtin lowering.
