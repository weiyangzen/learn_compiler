# Research: sources/llvm-project/clang/test/CodeGen/X86/amx_fp8_inline_asm.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amx_fp8_inline_asm.c`
- Purpose/config: Inline-assembly emission test for FP8 AMX mnemonics in `asm volatile` blocks under `+amx-fp8`. It checks the exact asm strings preserved in LLVM IR for `tdpbf8ps`, `tdpbhf8ps`, `tdphbf8ps`, and `tdphf8ps`.
- Integration/risks/study notes: Important integration point is not builtin lowering but parsing/preserving AMX FP8 instruction names and clobbers (`tmm0`, `tmm6`, `tmm7`, flags/memory). This is a formatting/parsing test, so it is sensitive to asm printer spelling.
