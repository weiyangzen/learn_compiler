# Research: sources/llvm-project/clang/test/APINotes/nullability.c

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/nullability.c`
- Purpose: verifies APINotes-driven nullability affects diagnostics and type printing.
- Important symbols/config: compiled with `-verify`; calls into `HeaderLib.h` expecting nullability warnings; final assignment expects a type mismatch showing `int * _Nonnull`.
- Dependencies/integration: includes `HeaderLib.h`.
- Risks/study notes: the test checks both call-site warnings and rewritten imported types, not just attribute presence.
