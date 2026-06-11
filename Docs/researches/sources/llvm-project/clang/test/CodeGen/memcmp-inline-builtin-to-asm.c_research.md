# Research: sources/llvm-project/clang/test/CodeGen/memcmp-inline-builtin-to-asm.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/memcmp-inline-builtin-to-asm.c`
Purpose: verifies that an inline user definition of `memcmp` is honored instead of folding straight to builtin IR. Key symbols/config: `AVAILABLE_EXTERNALLY` inline `memcmp` calling `__builtin_memcmp`, global `con_unify_unimap_p1`, and `con_unify_unimap_q1` calling `@memcmp`; integration role is builtin override/redefinition coverage; study note is the test expects a normal function call path, not direct `llvm.memcmp` lowering in the caller.
