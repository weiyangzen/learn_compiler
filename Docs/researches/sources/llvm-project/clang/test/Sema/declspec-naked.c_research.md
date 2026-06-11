# Research: sources/llvm-project/clang/test/Sema/declspec-naked.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/declspec-naked.c`
Target-specific `__declspec(naked)` acceptance test across x86, ARM, and x86_64 MSVC triples. Only `f` matters, but the run lines and preprocessor checks are the real configuration: x86/ARM should accept, x86_64 should error. ABI/tooling relevance is direct because `naked` suppresses normal prologue/epilogue generation.
