# Research: sources/llvm-project/clang/test/Sema/offsetof.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/offsetof.c`
- Purpose: general `__builtin_offsetof` semantic suite: constant expressions, nested designators, incomplete types, bitfields, and side-effectful indices.
- Key symbols: macro `offsetof`, `external_sun3_core`, `sockaddr_un`, forward `struct incomplete`, `has_bitfields`, `Array`.
- Integration/risk/study: especially useful for learning what Clang permits in builtin-offsetof designators and how it diagnoses incomplete or bit-field targets.
