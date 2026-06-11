# Research: sources/llvm-project/clang/test/Driver/no-integrated-as.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/no-integrated-as.c`
- Purpose: general `-no-integrated-as` regression test.
- Important configuration: i386 accepts and forwards `-no-integrated-as`; default and `-integrated-as` do not. PS5 must error because no external assembler is available, even without `-c`.
- Dependencies/integration: assembler tool availability and flag precedence.
- Risks/study notes: covers an old crash case on PS5.
