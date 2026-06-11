# Research: sources/llvm-project/clang/test/Modules/merge-vtable-codegen.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-vtable-codegen.cpp`
Purpose/role: ensures merged class definitions still produce correct vtable/codegen when one module reexports and another uses virtual methods. Important symbols/configuration: builds modules `b` and `c`, includes `c.h` then `b.h`, and calls `b(nullptr);` during LLVM emission. Dependencies/integration: `%S/Inputs/merge-vtable-codegen/merge-vtable-codegen.modulemap`. Risks/study notes: include order is intentionally important because only `b` defines behavior using `A`’s virtual method.
