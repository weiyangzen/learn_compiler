# Research: sources/llvm-project/clang/test/Sema/stdcall-fastcall-x64.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/stdcall-fastcall-x64.c`
Calling-convention attribute behavior on x86_64 Linux, where `stdcall`/`fastcall` are unsupported. It warns on non-function placement and on unsupported CCs across several attribute combinations, rather than producing i386-style compatibility errors. This is target-specific ABI diagnostics.
