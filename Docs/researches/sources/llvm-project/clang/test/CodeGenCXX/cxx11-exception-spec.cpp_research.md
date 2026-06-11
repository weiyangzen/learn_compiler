# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx11-exception-spec.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-exception-spec.cpp`
Checks that dependent `noexcept(sizeof(T)==4)` propagates to IR `nounwind` on definitions, declarations, member templates, pointers-to-functions, and nested template members. Key symbols are templates `f`, `g`, `S::f`, `S::g`, `Nested::f`, and callers `h`, `i`, `j`; the risk is inconsistent instantiation of exception specs between declarations and emitted definitions.
