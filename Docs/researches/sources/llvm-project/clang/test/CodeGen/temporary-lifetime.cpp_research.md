# Research: sources/llvm-project/clang/test/CodeGen/temporary-lifetime.cpp

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/temporary-lifetime.cpp`
Purpose: broad coverage for temporary lifetime markers with and without a destructor. Symbols `A`, `Foo`, `Bar`, `Baz`, and `Test1`-`Test7` exercise scope blocks, nested refs, `if`/`for` initializers, scalar temporaries, and class temporaries under `WITH_DTOR`; the fragile area is full-expression cleanup ordering and destructor-sensitive emission of `lifetime.start/end`.
