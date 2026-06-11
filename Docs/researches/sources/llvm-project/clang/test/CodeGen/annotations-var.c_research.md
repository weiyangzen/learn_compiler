# Research: sources/llvm-project/clang/test/CodeGen/annotations-var.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/annotations-var.c`
Purpose: tests local-variable, undefined local, and parameter annotations via `llvm.var.annotation`, and ensures code after `return` does not emit stray instructions. Important symbols/config: annotated parameter `v` in `foo`, locals in `local`, `local_after_return`, `undef`, and multiple metadata strings `param_ann_*`, `localvar_ann_*`, `undefvar_ann_0`; integration is stack-slot annotation emission. Risks/study notes: annotations must be emitted in a valid basic block and merged correctly across redeclared parameter attributes.
