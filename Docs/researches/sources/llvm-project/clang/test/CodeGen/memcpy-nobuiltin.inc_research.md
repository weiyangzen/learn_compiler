# Research: sources/llvm-project/clang/test/CodeGen/memcpy-nobuiltin.inc

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/memcpy-nobuiltin.inc`
Purpose: helper include supplying alternate inline `memcpy` definitions. Key symbols/config: plain extern declaration, optional always-inline byte loop, and optional self-recursive wrapper; integration role is shared source fixture for the parent test; study note is the byte loop form intentionally avoids builtin emission while the self-reference form stresses wrapper synthesis.
