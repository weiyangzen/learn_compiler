# Research: sources/llvm-project/clang/test/CodeGen/X86/rtm-builtins.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/rtm-builtins.c`
- Purpose: verifies Intel RTM intrinsics lower directly to LLVM x86 transaction intrinsics.
- Key symbols/config: `_xbegin`, `_xend`, `_xabort(2)`, `_xtest`; run line requires `-target-feature +rtm`.
- Dependencies/integration: uses `<immintrin.h>`; checks front-end header wrappers map to `llvm.x86.xbegin/xend/xabort/xtest`.
- Risks/study notes: immediate argument on `_xabort` is baked into IR here; coverage is only codegen presence, not feature gating failures or runtime semantics.
