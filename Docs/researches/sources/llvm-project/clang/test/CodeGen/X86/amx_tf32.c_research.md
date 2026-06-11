# Research: sources/llvm-project/clang/test/CodeGen/X86/amx_tf32.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amx_tf32.c`
- Purpose/config: Smoke test for low-level TF32 AMX builtin `_tile_mmultf32ps` under `+amx-tile +amx-tf32`, expecting `llvm.x86.tmmultf32ps`.
- Integration/risks/study notes: This is the raw builtin version; typed API, diagnostics, and inline asm are split into sibling files. Useful as the simplest proof that the builtin name is wired.
