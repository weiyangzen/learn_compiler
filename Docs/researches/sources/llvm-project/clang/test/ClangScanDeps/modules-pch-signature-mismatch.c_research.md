# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-pch-signature-mismatch.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-pch-signature-mismatch.c`
Negative test for stale PCH module signatures when `-Xclang -fmodules-hash-content` is in use. It scans/builds module `A` and a PCH, swaps `a.h` for same-length `a_alt.h`, rebuilds `A`, then scans a TU using the old PCH; the required diagnostic sequence proves `clang-scan-deps` validates precompiled-file signatures during scanning, not only later compilation.
