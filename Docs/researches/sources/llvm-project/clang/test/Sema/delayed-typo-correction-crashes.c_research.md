# Research: sources/llvm-project/clang/test/Sema/delayed-typo-correction-crashes.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/delayed-typo-correction-crashes.c`
Regression test for crash resistance when delayed typo correction meets unrelated semantic errors. `GH137860_test`, block variable `GH69470`, and `GH69874` intentionally reference undeclared identifiers like `UINT8_MIN`, `j`, `a`, and `a_struct`; integration role is “fail cleanly, don’t crash” under error recovery. Study note: the extra atomic/member-access error in `GH137860_test` ensures multiple diagnostics coexist.
