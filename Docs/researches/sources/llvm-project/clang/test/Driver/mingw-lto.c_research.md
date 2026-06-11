# Research: sources/llvm-project/clang/test/Driver/mingw-lto.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mingw-lto.c`
Purpose: documents that default MinGW `bfd` linking cannot handle LLVM bitcode LTO, but `lld` can, and that `-femulated-tls` is forwarded as an LTO plugin option. Integration role: toolchain capability gating around LTO on Windows GNU. Study note: the positive path is intentionally `-###` only.
