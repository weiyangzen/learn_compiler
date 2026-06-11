# Research: sources/llvm-project/clang/test/Driver/cl-link.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/cl-link.c`
- Purpose: tests clang-cl linker argument forwarding and runtime-link behavior.
- Key coverage: `/link` parsing, ASan runtime libraries for EXE and DLL modes, `/MD` vs static-thunk behavior, `/Zi` debug linking, `/libpath` handling, missing object/lib tolerance, `-fuse-ld=lld`, LTO sample profile forwarding, and `-Xlinker`.
- Dependencies/integration: `%clang_cl -###`, `link.exe` vs `lld-link`, sanitizer runtimes.
- Risks/study notes: very order-sensitive and runtime-library-sensitive; linker command construction is the main contract.
