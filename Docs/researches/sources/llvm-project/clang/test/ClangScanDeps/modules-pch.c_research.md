# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-pch.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-pch.c`
Comprehensive PCH integration test: scan/build PCH-side modules (`ModCommon1`, `ModCommon2`, `ModPCH`), then scan/build a TU and a TU that shares common modules with the PCH. Important checks are that dependency scanning itself does not create the PCH file, TU scans depend on `pch.h.pch`, and common modules may be referenced by explicit `-fmodule-file` without being redundantly rebuilt.
