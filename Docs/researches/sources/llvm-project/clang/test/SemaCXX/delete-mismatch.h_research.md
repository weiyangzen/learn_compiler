# Research: sources/llvm-project/clang/test/SemaCXX/delete-mismatch.h

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/delete-mismatch.h`
Purpose: shared header for PCH tests that records allocation form and diagnoses `delete` vs `new[]` mismatch with fix-it hints. Key symbol is `pch_test::X` with `a(new int[1])` and `delete a`. Integration role: supplies a stable PCH-visible allocation provenance case; risk is losing mismatch tracking across serialization.
