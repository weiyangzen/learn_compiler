# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Solaris.h

Source group: `group-004906-0c926897d96d`
Grouped report: `Docs/researches/groups/group-004906-0c926897d96d_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Solaris.h`
- Purpose: declares Solaris assembler/linker tools and the Solaris toolchain interface.
- Important symbols: `tools::solaris::Assembler`, `tools::solaris::Linker`, `toolchains::Solaris`, `isLinkerGnuLd`.
- Dependencies: `Generic_ELF`, GNU assembler base.
- Integration role: exposes Solaris-specific system include/libstdc++ include handling, sanitizer support, default linker selection, and custom assembler/linker builders.
- Risks: mixed GNU/native linker support means callers should not assume one flag vocabulary.
- Study notes: header flags the central architectural choice: GNU-style assembler with selectable GNU or Solaris linker.
