# Research: sources/llvm-project/clang/test/Sema/attr-target-version.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/attr-target-version.c`
Purpose: AArch64 `target_version(...)` multiversioning test suite. Important coverage includes duplicate/default redefinitions (`dup*`), mixing `target_version` with plain `target`, canonicalization-sensitive redecls (`one`), `main` prohibition, default-version placement flexibility, unsupported strings/priority syntax, prototype/calling-convention/return-type validation, and first-use-before-versioning (`def`). Integration role: defines Sema behavior for AArch64 feature-version strings and priority parsing; risk/study note: ordering and exact attribute spelling matter, and this file shows where Clang treats strings as semantically identical vs textually distinct.
