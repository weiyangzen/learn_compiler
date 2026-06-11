# Research: sources/llvm-project/clang/test/ClangScanDeps/diagnostic-pragmas.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/diagnostic-pragmas.c`
Checks that dependency scanning respects diagnostic pragmas closely enough to avoid introducing extra errors compared with normal compilation. The embedded module includes a non-modular include under `#pragma clang diagnostic ignored`, so scan-deps must not mishandle warning state.
