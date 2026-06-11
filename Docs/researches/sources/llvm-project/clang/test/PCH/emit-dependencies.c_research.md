# Research: sources/llvm-project/clang/test/PCH/emit-dependencies.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/emit-dependencies.c`
Purpose: ensures dependency emission for a TU that includes a PCH still lists the original header dependency. Important symbol is `main()` calling `f()`, with `FileCheck` expecting `chain-decls1.h` in the depfile. Dependencies/integration: dependency scanner aware of PCH input sources. Risk/study note: build-system correctness test.
