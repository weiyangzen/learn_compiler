# Research: sources/llvm-project/clang/test/CodeCompletion/macros-in-modules.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/macros-in-modules.c`
Ensures macro completion still sees macros provided by module headers. `foo.h` defines `FOO_MACRO` inside module `Foo`; completion at `int x =` should list it both with and without `-fmodules`, which matters because module imports can hide textual macro provenance.
