# Research: sources/llvm-project/clang/test/Sema/attr-cleanup.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-cleanup.c`
Purpose: broad semantic test for `cleanup` on locals. Important symbols are cleanup callbacks `c1`..`c5`, local/global misuse cases, compatibility checks on callback signature and pointee alignment, the special `free` warning path, and interaction with `enforce_tcb`. Integration role: ensures Clang models `cleanup` as a local-variable-only attribute and validates callable target shape before later CFG/lifetime passes rely on it. Risks/study notes: one testcase documents GCC-compatible oddity (`void c4(_Bool)` used for `void*`), and TCB enforcement shows cleanup calls participate in policy checking.
