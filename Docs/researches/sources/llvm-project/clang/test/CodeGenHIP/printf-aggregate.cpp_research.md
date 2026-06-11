# Research: sources/llvm-project/clang/test/CodeGenHIP/printf-aggregate.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenHIP/printf-aggregate.cpp`
- Purpose: negative test that device `printf` rejects non-scalar aggregate args.
- Key items: `Struct`, `PrintfNonScalar`, expected warning plus error on `printf("%d", Struct())`.
- Role/risk/study: front-end diagnostic coverage for unsupported lowering cases.
