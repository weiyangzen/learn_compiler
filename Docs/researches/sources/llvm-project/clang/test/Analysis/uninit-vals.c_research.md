# Research: sources/llvm-project/clang/test/Analysis/uninit-vals.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/uninit-vals.c`
- `Purpose:` Broad C regression suite for uninitialized-value diagnostics.
- `Key symbols/config:` Covers uninitialized arguments, arithmetic, dereferences, partial struct initialization, invalidation through calls, nonnull-attribute regressions, union/struct initializers with side effects, bad function-pointer casts, blocks, and partially initialized return structs.
- `Dependencies/integration:` Uses `core` with text output and blocks enabled.
- `Risks/study notes:` Key study points are aggregate invalidation (`rdar_6451816`), side-effectful initializers (`pr4631`), and preserving uninitialized-subfield diagnostics across returns (`getHalfPoint`).
