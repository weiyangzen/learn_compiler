# Research: sources/llvm-project/clang/test/Driver/aix-data-sections.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aix-data-sections.c`
Purpose: verifies `-fdata-sections` is on by default for AIX. Important check is a single `CHECK` against the cc1 line. Integration role: protects an AIX default that likely matters for TLS/layout/linker semantics; risk is straightforward default-policy drift.
