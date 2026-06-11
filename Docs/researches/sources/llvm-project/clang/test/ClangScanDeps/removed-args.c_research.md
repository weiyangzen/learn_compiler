# Research: sources/llvm-project/clang/test/ClangScanDeps/removed-args.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/removed-args.c`
Regression for command-line canonicalization: module and TU command lines must strip args that are invalid/noisy for explicit module builds (`-include`, debug/coverage/profile paths, module cache/session/pruning args, etc.). The visible file only shows the PCH-specific second half in detail, but together the checks document which argument classes are intentionally removed to stabilize module identity.
