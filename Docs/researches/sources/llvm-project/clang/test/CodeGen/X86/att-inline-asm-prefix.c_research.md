# Research: sources/llvm-project/clang/test/CodeGen/X86/att-inline-asm-prefix.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/att-inline-asm-prefix.c`
- Purpose/config: Assembler/printer test requiring an x86 target, checking that inline-asm instruction prefixes like `{vex}`, `{vex2}`, `{vex3}`, `{evex}`, `{disp8}`, and `{disp32}` are preserved in emitted assembly.
- Integration/risks/study notes: This is not about LLVM IR intrinsics; it tests text preservation through Clang’s inline-asm path into assembly output. Good study note for target-specific asm dialect extensions that must survive frontend parsing unchanged.
