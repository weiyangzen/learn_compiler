# Research: sources/llvm-project/clang/test/InterfaceStubs/class-template-specialization.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/class-template-specialization.cpp`
Purpose: checks which symbols from a visibility-annotated class template specialization become stub-visible versus merely object-file-visible. Important symbols: `n::S<T>` with default-visible `func`, hidden `operator()`, and caller `g()`. Dependencies: Linux/x86 target and ELF symbol reading. Integration: compares interface-stub filtering against actual object symbols. Risks/study: key edge is that hidden weak methods exist in ELF but should be omitted from stubs.
