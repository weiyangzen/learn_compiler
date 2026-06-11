# Research: sources/llvm-project/clang/test/CodeGen/X86/sha-builtins.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/sha-builtins.c`
- Purpose: codegen coverage for SHA1/SHA256 x86 intrinsics.
- Key symbols/config: `_mm_sha1rnds4_epu32`, `_mm_sha1nexte_epu32`, `_mm_sha1msg1_epu32`, `_mm_sha1msg2_epu32`, `_mm_sha256rnds2_epu32`, `_mm_sha256msg1_epu32`, `_mm_sha256msg2_epu32`; run line uses `+sha` and `-flax-vector-conversions=none`.
- Dependencies/integration: depends on `<immintrin.h>`; validates mapping to `llvm.x86.sha*` vector intrinsics over `<4 x i32>`.
- Risks/study notes: `sha1rnds4` includes an immediate selector but this file only exercises one valid constant; no negative tests for invalid immediates.
