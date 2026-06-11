# Research: sources/llvm-project/clang/test/InterfaceStubs/hidden-class-inheritance.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/hidden-class-inheritance.cpp`
Purpose: matrix test for how class and method visibility across base/derived classes affects exported virtual/ctor/dtor symbols. Important config: macro-controlled `HIDDEN`/default visibility on parent/child class and methods; symbols for `S`, `C`, destructors, and methods `m`/`n`. Integration: compares interface-stub filtering with ELF weak/default/hidden symbols. Risks/study: nuanced Itanium ABI behavior; comments note missing complete ctor/dtor materialization.
