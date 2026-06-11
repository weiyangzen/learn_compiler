# Research: sources/llvm-project/clang/test/CodeGenCXX/call-arg-zero-temp.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/call-arg-zero-temp.cpp`
- Purpose: assembly-level regression for passing a zero-initialized temporary aggregate by value.
- Key pieces: POD `obj`, `foo(obj)`, `main()` calling `foo(obj())`; dual RUN lines cover LP64 and LP32 Darwin.
- Integration / risks / study notes: only checks the call survives with the right symbol name, so it is a narrow ABI smoke test rather than full calling-convention validation.
