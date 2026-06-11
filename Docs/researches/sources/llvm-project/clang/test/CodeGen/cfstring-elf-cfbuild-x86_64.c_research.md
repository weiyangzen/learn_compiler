# Research: sources/llvm-project/clang/test/CodeGen/cfstring-elf-cfbuild-x86_64.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfstring-elf-cfbuild-x86_64.c`
- Purpose: checks ELF lowering of constant CFStrings and the external/defined form of `__CFConstantStringClassReference` under CF-building and non-CF-building modes.
- Important symbols/configuration: macros `CF_BUILDING_CF`, `DECL`, `DEFN`, `EXTERN`; target `x86_64-elf`.
- Dependencies/integration: validates whether `__CFConstantStringClassReference` is emitted as external `[0 x i32]`, a defined `[32 x i64]`, or a fallback `[1 x i64]`, and that the string literal lives in `.rodata`.
- Risks/study notes: this is target-ABI-sensitive; array element types and alignments differ depending on whether the reference is being declared or synthesized.
