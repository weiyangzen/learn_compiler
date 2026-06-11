# Research: sources/llvm-project/clang/test/CodeGen/catch-nullptr-and-nonzero-offset.c

Source group: `group-005762-612fe9456360`
Grouped report: `Docs/researches/groups/group-005762-612fe9456360_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-nullptr-and-nonzero-offset.c`
- Purpose: broad pointer-overflow regression suite for variable/constant offsets, null bases, `void*` arithmetic extension handling, and constant-null expressions.
- Important symbols/configuration: functions `var_var`, `var_zero`, `var_one`, `var_allones`, `nullptr_var`, `nullptr_zero`, `nullptr_one_BAD`, `nullptr_allones_BAD`, `void_ptr`, and `constant_null_add`; `CHECK-SANITIZE-ANYRECOVER` metadata spans lines `100` through `1800`.
- Dependencies/integration: validates the same pointer-overflow lowering machinery as the previous file, but across constant-folded and non-folded paths, plus the C vs C++ difference where `void*` arithmetic becomes `char*` in C++.
- Risks/study notes: the comments explicitly document the null-status invariant for inbounds GEP in LLVM IR, which is the conceptual basis for the checks. `constant_null_add` is especially valuable because it shows the frontend can skip GEP entirely and still emit a direct null/non-null guard on the integer offset.
