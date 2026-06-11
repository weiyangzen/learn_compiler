# Research: sources/llvm-project/clang/test/Frontend/optimization-remark-new-pm.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/optimization-remark-new-pm.c`
Purpose: new-pass-manager remark test for inline success and failure. Integration is O1 inlining under the new PM; `foo` must inline and `foz` must be rejected twice because the inliner runs twice.
