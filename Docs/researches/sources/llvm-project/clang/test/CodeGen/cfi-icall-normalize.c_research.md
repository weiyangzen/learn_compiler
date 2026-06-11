# Research: sources/llvm-project/clang/test/CodeGen/cfi-icall-normalize.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-icall-normalize.c`
- Purpose: verifies experimental integer normalization in CFI type metadata for many scalar function signatures.
- Important symbols/configuration: `-fsanitize-cfi-icall -fsanitize-trap=cfi-icall -fsanitize-cfi-icall-experimental-normalize-integers`; `foo0` through `foo23` enumerate signed/unsigned integer widths and arities.
- Dependencies/integration: checks emitted `!type` metadata strings such as `u2i8`, `u3i32`, `u3u64`, etc., all with `.normalized` suffixes.
- Risks/study notes: this file is effectively a type-encoding matrix; regressions here usually mean canonicalization changes that can break cross-language or cross-frontend CFI interoperability.
