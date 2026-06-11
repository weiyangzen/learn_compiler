# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-no-undeclared-includes.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-no-undeclared-includes.c`
Validates interaction between module scanning and `[no_undeclared_includes]`: `user.h` uses `__has_include("undeclared.h")`, but the scanner/compiler should pretend undeclared module headers are unavailable. The scan still tracks `undeclared/module.modulemap` as a file dependency via search configuration, yet only builds module `User`; this is important for include-visibility semantics and avoiding false textual reachability.
