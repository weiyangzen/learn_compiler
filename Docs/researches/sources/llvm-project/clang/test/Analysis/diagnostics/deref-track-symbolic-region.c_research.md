# Research: sources/llvm-project/clang/test/Analysis/diagnostics/deref-track-symbolic-region.c

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/deref-track-symbolic-region.c`
Path-note regression for tracking nullness through struct fields. After `syz.x` is assigned from `foo()`, the analyzer must preserve the field-origin note through both direct field dereference and a copied local pointer.
