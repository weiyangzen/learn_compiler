# Research: sources/llvm-project/clang/unittests/Frontend/UtilsTest.cpp

Source group: `group-006124-103b92240206`
Grouped report: `Docs/researches/groups/group-006124-103b92240206_research.md`

## `sources/llvm-project/clang/unittests/Frontend/UtilsTest.cpp`
- Purpose: exercises `createInvocation` / build-invocation helpers around multi-job recovery and optional precompiled-header probing.
- Important symbols: `CreateInvocationOptions`, `RecoverOnError`, `ProbePrecompiled`, `createInvocation`.
- Dependencies: driver/frontend invocation creation, in-memory VFS, diagnostics setup, gmock `ElementsAre`.
- Integration role: ensures command-line-to-`CompilerInvocation` construction preserves intended semantics when the driver yields multiple jobs or when `.pch` probing is enabled.
- Risks/study notes: `ProbePrecompiled` deliberately changes `-include foo.h` handling based on `foo.h.pch` existence; default behavior must not silently rewrite includes.
