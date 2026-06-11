# Research: sources/llvm-project/clang/test/CodeGen/no-builtin-2.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/no-builtin-2.c`
Purpose: tests per-function `no_builtin` attributes in C and their effect on call folding to LLVM memory intrinsics.  
Important symbols/configuration: `foo1` through `foo4`; attribute spellings `no_builtin("memset")`, `no_builtin("memset","memcpy")`, and bare `no_builtin`; attribute groups are checked explicitly.  
Dependencies/integration: depends on Clang attaching function attributes that suppress builtin recognition selectively while still allowing unaffected calls like `memmove` to lower normally.  
Risks/study notes: distinguishes source-level declaration names from IR intrinsic conversion; useful for understanding attribute-to-IR metadata mapping.
