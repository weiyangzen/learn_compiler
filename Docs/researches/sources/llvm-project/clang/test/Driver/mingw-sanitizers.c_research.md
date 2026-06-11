# Research: sources/llvm-project/clang/test/Driver/mingw-sanitizers.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mingw-sanitizers.c`
Purpose: verifies MinGW ASan link ordering and runtime thunk requirements for i686 and x86_64, ensuring sanitizer runtimes are inserted before user libraries are reintroduced in the final order. It also checks arch-specific required interceptor symbol names and whole-archive use of the runtime thunk. Integration role: Windows GNU sanitizer link orchestration. Risk: linker order is exact and platform-sensitive.
