# Research: sources/llvm-project/clang/test/Sema/enable_if-ext.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/enable_if-ext.c`
Pedantic warning test for the spelling `enable_if` / `__enable_if__` as a Clang extension, including suppression under `#pragma clang system_header`. Symbols `f`-`m` are trivial; the integration role is attribute-extension warning policy, not overload semantics. Study note: the file self-includes to exercise declaration parsing in both normal and system-header contexts.
