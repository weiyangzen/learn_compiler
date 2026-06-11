# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-full-output-tu-order.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-full-output-tu-order.c`
Output-order stability test. Two CDB entries compile the same `tu.c` with `-DONE` and `-DTWO`; the JSON `translation-units` array must preserve input order.
