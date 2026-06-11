# Research: sources/llvm-project/clang/test/SemaCXX/warn-undefined-internal.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-undefined-internal.cpp`
Purpose: verifies `-Wundefined-internal` on local classes with virtual methods declared but never defined. Each test defines a function-local `struct S { virtual void f(); };`, instantiates it, and expects both a warning on the undefined internal-linkage method and a note on the use site. Integration role is tiny but important: ensure local-type virtual members participate in undefined-internal diagnostics. Risk is low; the file is purely a two-case regression lock.
