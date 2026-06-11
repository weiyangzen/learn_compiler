# Research: sources/llvm-project/clang/test/CodeGenCXX/cfi-icall-noexcept.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-icall-noexcept.cpp`
- Purpose: verifies CFI-icall type metadata canonicalizes away `noexcept`.
- Key pieces: single function `f() noexcept` and its emitted `!type` metadata.
- Integration / risks / study notes: small but important ABI/canonicalization check; a mismatch would fragment identical function types across CFI.
