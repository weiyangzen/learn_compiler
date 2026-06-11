# Research: sources/llvm-project/clang/test/CodeGen/builtin-preserve-access-index-typedef.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-preserve-access-index-typedef.c`
BPF-only debug-info test for `preserve_access_index` applied via `#pragma clang attribute` to typedef’d records/unions. It checks that field access lowers to `llvm.preserve.{struct,union}.access.index` with metadata pointing at the typedef/const-derived `DI` nodes, which matters for BPF CO-RE-style type-preserving relocation.
