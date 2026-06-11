# Research: sources/llvm-project/clang/test/Driver/darwin-ld-demangle-lld.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-ld-demangle-lld.c`
Purpose: verifies Darwin always passes `-demangle` when `-fuse-ld=lld`. Dependencies are `Inputs/lld` and FileCheck. Role: small lld integration contract; risk is special-casing lld differently from ld64.
