# Research: sources/llvm-project/clang/test/Lexer/has_feature_cfi.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/has_feature_cfi.c`
Purpose: feature-macro coverage for CFI- and KCFI-related sanitizers and submodes. Important symbols/config: probes `cfi_sanitizer`, `kcfi`, `cfi_cast_strict_sanitizer`, `cfi_derived_cast_sanitizer`, `cfi_icall_sanitizer`, `cfi_mfcall_sanitizer`, `cfi_unrelated_cast_sanitizer`, `cfi_nvcall_sanitizer`, and `cfi_vcall_sanitizer`. Dependencies/integration: requires specific target/support flags such as LTO and hidden visibility for some CFI modes. Risks/study notes: demonstrates that “cfi enabled” and particular CFI subfeatures are separate queries.
