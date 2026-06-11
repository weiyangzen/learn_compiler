# Research: sources/llvm-project/clang/test/CodeGen/darwin-thread-specifier.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/darwin-thread-specifier.c`
Purpose: confirms `__thread` becomes `thread_local` on supported Darwin targets. Symbol `b` is the only probe; this is ABI/storage-class coverage with risk around TLS support gating by target OS version.
