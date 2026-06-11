# Research: sources/llvm-project/clang/test/CodeGen/memcpy-inline-builtin.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/memcpy-inline-builtin.c`
Purpose: end-to-end test for inline builtin wrappers of `memcpy` and `memmove`, including alternate attribute spelling and function-pointer use. Key symbols/config: `AVAILABLE_EXTERNALLY`, inline asm markers, builtin calls lowered to `llvm.memcpy`/`llvm.memmove`, wrapper calls in `foo`/`foo_alt`, and pointer selection in `bar`/`bar_alt`; integration role is the main regression test for Clang’s “rename inline builtin wrapper, but keep direct symbol semantics” behavior; risk/study note is direct calls inline through helper bodies, but taking the function address still targets the public symbol.
