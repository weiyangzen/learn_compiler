# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-part-1a.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-part-1a.cpp`
Purpose: verifies mangling of an exported function from a module partition interface. Important symbols are `export module Foo:inter` and `Frob()`, checked as `_ZW3Foo4Frobv`. Integration role: partition name should not leak into the symbol beyond the owning module’s external ABI.
