# Research: sources/llvm-project/clang/test/Sema/attr-nonstring_safe.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-nonstring_safe.c`
Purpose: complementary “safe” cases showing when C accepts exact-size arrays containing embedded `\0` while C++ rejects them more strictly. The file also checks alternate character encodings, list initialization, and zero-length arrays; study note: this is a language-mode diagnostics boundary test, not attribute parsing proper.
