# Research: sources/llvm-project/clang/test/CodeGen/memcpy-no-nobuiltin-if-not-emitted.cpp

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/memcpy-no-nobuiltin-if-not-emitted.cpp`
Purpose: regression test that merely referencing `memcpy` does not force a `nobuiltin` emission side effect. Key symbols/config: inline builtin-backed `memcpy`, out-of-line declaration, and `a()` evaluating `(void)memcpy`; integration role is metadata/attribute cleanliness coverage; study note is there is no actual call here, so builtin suppression should stay absent.
