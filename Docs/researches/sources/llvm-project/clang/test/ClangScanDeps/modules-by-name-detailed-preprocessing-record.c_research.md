# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-by-name-detailed-preprocessing-record.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-by-name-detailed-preprocessing-record.c`
UAF regression for scanning multiple modules by name with `-detailed-preprocessing-record`. Modules `A` and `B` are trivial; the real purpose is proving scan-deps can reuse a compiler instance and tear down PP callbacks safely between by-name scans.
