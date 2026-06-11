# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-compatibility.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-compatibility.cpp`
Purpose: checks two MS-compatibility behaviors: static const template member emission and pseudo-destructor handling on `void*`. Key symbols are `S<char>::x`, `destroy(T*)`, and `f()` calling `destroy((void*)&a)`, with FileCheck asserting mangled names and that the pseudo-dtor path emits no calls. Dependencies/integration: MS compatibility mode on Win32 codegen. Risks/study notes: catches accidental emission of destructor calls for `void` pseudo-dtors and symbol/linkage mismatches for specialized static data.
