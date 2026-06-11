# Research: sources/llvm-project/clang/test/Index/Inputs/crash-recovery-code-complete-remap.c

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/Inputs/crash-recovery-code-complete-remap.c`
Deliberate crash-recovery test input: emits a warning, then triggers `#pragma clang __debug crash`, with RUN lines expecting reparse failure under file remapping. Integration role is robustness verification for code-completion/reparse paths.
