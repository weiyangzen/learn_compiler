# Research: sources/llvm-project/clang/test/CodeGen/builtin-allow-sanitize-check.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-allow-sanitize-check.c`
Purpose: raw emission matrix for `__builtin_allow_sanitize_check` under different sanitizer configurations. `test_address`, `test_thread`, `test_memory`, `test_hwaddress`, and kernel variants verify only the active sanitizer family lowers to `llvm.allow.sanitize.*`, while all other cases become `false`. Integration role: maps string names to sanitizer-specific intrinsics and feature gating. Risk/study note: `kernel-address` aliases AddressSanitizer and `kernel-memory` aliases MemorySanitizer in this API.
