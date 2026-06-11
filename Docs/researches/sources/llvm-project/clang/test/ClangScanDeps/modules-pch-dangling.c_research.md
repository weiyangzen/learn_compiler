# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-pch-dangling.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-pch-dangling.c`
Stress test for scanning a TU whose PCH exposes many explicitly built modules; the historical bug was a dangling iterator when 16+ retrieved modules were processed. Symbols are synthetic modules `mod_00` through `mod_16` plus umbrella `mod`; there is little semantic complexity, but it is ABI/tooling-relevant because it covers scanner state lifetime under large module sets.
