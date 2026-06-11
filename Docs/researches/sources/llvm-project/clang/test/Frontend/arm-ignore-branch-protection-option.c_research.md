# Research: sources/llvm-project/clang/test/Frontend/arm-ignore-branch-protection-option.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/arm-ignore-branch-protection-option.c`
Purpose: tests warning when global branch-protection option is ignored for a function retargeted to unsupported `cortex-m0`. Symbols/config: target attr `arch=cortex-m0`, module-level attr still expected. Deps/integration: interaction between TU-wide options and per-function target attrs. Risks/study: function attrs should be suppressed while module metadata remains.
