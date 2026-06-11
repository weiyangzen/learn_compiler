# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx1z-class-deduction.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-class-deduction.cpp`
Purpose: tests class template argument deduction and deduction-guide-driven constructor selection in emitted IR names. Important symbols are `A` with guides, imported `B`, nested `X::C`, and templates `g/h/i`; checks mostly assert mangled names proving deduction happened through guides and dependent contexts. Integration role: small but important coverage for semantic deduction feeding CodeGen’s chosen constructor instantiations.
