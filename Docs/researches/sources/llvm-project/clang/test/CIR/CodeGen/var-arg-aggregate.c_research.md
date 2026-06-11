# Research: sources/llvm-project/clang/test/CIR/CodeGen/var-arg-aggregate.c

Source group: `group-005063-61bc7b1df8ea`
Grouped report: `Docs/researches/groups/group-005063-61bc7b1df8ea_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/var-arg-aggregate.c`
Purpose: validates `__builtin_va_arg` for an aggregate return type in CIR and compares lowered ABI behavior.

Important symbols/configuration: `struct Bar` and `varargs_aggregate(int count, ...)`. CIR uses `cir.va_start`, `cir.va_arg` returning `!rec_Bar`, temporary `vaarg.tmp`, `cir.copy`, and `cir.va_end`.

Dependencies/integration: depends on target `__va_list_tag` ABI and LLVM varargs intrinsics. CIR models aggregate fetch at a high level; LLVM emits `va_arg ptr ..., %struct.Bar`; OGCG exposes the ABI split between register and memory paths and copies 12 bytes with `llvm.memcpy`.

Risks/study notes: aggregate varargs are ABI-sensitive. The contrast between direct CIR `va_arg` of a record and OGCG’s explicit register/overflow handling is the main thing to study.
