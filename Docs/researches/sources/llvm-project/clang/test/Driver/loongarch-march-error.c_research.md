# Research: sources/llvm-project/clang/test/Driver/loongarch-march-error.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-march-error.c`
Purpose: negative test for unsupported LoongArch CPU names supplied through `-march`. Important checks assert the exact unknown-CPU diagnostic and that valid CPU names are listed in the follow-up note; integration role is target-CPU validation and user guidance. Risk: valid-CPU list wording can change as support expands.
