# Research: sources/llvm-project/clang/test/CodeGenCXX/ubsan-nullability-assign.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-nullability-assign.cpp`
Purpose: verify nullability-assignment checks when storing into `_Nonnull` fields inside structs and unions. `f1(int *p)` writes through `u.s1.p` and `u.s2.s1.p`, expecting null checks and `__ubsan_handle_type_mismatch` before the store. Risk is union/member-path lowering bypassing field-level nullability instrumentation.
