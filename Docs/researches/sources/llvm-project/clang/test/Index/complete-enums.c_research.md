# Research: sources/llvm-project/clang/test/Index/complete-enums.c

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-enums.c`
Purpose: C enum completion regression that also checks deprecated-attribute propagation. The important behavior is scoped by completion position: after `case` only enum constants should appear, each marked `(deprecated)` because the enum type itself is deprecated.
