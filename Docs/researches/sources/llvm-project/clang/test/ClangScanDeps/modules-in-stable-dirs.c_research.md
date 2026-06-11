# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-in-stable-dirs.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-in-stable-dirs.c`
Exercises `is-in-stable-directories` propagation for modules found entirely under a sysroot-like tree, including a second compile that introduces `-ivfsoverlay` and a local fallback header outside the SDK. Important symbols/configuration are modules `A/B/C/D/NotInSDK`, `USE_VFS`, sysroot search flags, and the overlay JSON; risk-wise, the test proves only `A` remains “stable” and guards against over-marking transitive/localized modules.
