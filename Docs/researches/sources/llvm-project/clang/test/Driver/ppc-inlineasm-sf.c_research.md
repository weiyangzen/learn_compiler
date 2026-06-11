# Research: sources/llvm-project/clang/test/Driver/ppc-inlineasm-sf.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/ppc-inlineasm-sf.c`
Frontend validation test for inline-asm constraints under `-msoft-float`. It ensures floating/vector register constraints `=f`, `=d`, and `=v` are rejected on soft-float PPC; integration role is target-feature-aware asm constraint checking. Risk is low, but this is a good study file for user-visible asm diagnostics driven by target mode.
