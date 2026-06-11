# Research: sources/llvm-project/clang/test/Sema/warn-unused-variables-werror.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-unused-variables-werror.c`
Minimal escalation test showing `-Wunused-variable` becomes errors under `-Werror`. Two unused locals in one function must both error. Pure warning-policy coverage.
