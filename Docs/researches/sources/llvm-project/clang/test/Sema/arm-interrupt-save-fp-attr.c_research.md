# Research: sources/llvm-project/clang/test/Sema/arm-interrupt-save-fp-attr.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-interrupt-save-fp-attr.c`
Parallel validator for `interrupt_save_fp`. On non-VFP targets it warns the attribute degrades to regular `interrupt`; on VFP targets it checks argument parsing and forbids direct calls just like `interrupt`. Study note: this file documents the only semantic delta from `interrupt`: FP-state preservation intent.
