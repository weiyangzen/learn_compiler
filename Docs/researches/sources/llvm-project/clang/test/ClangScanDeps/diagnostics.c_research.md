# Research: sources/llvm-project/clang/test/ClangScanDeps/diagnostics.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/diagnostics.c`
JSON-output test showing scan-deps preserves non-fatal diagnostic configuration. The command intentionally uses an invalid iOS simulator target plus `-Wno-error=invalid-ios-deployment-target`; the important result is successful JSON with module/TU deps and no hard error.
