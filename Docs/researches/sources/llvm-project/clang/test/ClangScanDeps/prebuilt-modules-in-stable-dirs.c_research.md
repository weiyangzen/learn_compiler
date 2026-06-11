# Research: sources/llvm-project/clang/test/ClangScanDeps/prebuilt-modules-in-stable-dirs.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/prebuilt-modules-in-stable-dirs.c`
Regression for `is-in-stable-directories` in the presence of prebuilt modules and PCH reuse. `A` is fully SDK-resident, while `B/B_transitive/C/D` can pull in overlaid local content through `B_vfs.h`; the test ensures only modules whose full closure stays stable are marked as such during both PCH and client scans.
