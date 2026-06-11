# Research: sources/llvm-project/clang/test/InterfaceStubs/function-template-specialization.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/function-template-specialization.cpp`
Purpose: tests when function template instantiations/specializations become real symbols and therefore interface-stub entries. Important symbols/config: `templateFunction<T>`, `USE_TEMPLATE_FUNCTION`, `SPECIALIZE_TEMPLATE_FUNCTION`, specialization declaration, and `foo`. Integration: compares stub emission with object-file `nm` output. Risks/study: file documents a known over-emission TODO for declared specialization without explicit user.
