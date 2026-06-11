# Research: sources/llvm-project/clang/test/CIR/CodeGen/var_arg.c

Source group: `group-005063-61bc7b1df8ea`
Grouped report: `Docs/researches/groups/group-005063-61bc7b1df8ea_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/var_arg.c`
Purpose: comprehensive varargs builtin coverage for scalar `va_arg`, `stdarg_start`, `va_copy`, and a C23-style non-count first fixed parameter.

Important symbols/configuration: canonical `!rec___va_list_tag`, functions `varargs`, `stdarg_start`, `stdarg_copy`, and `varargs_new`. CIR uses `cir.va_start`, `cir.va_arg`, `cir.va_end`, and `cir.va_copy` after array-to-pointer decay of the local `__builtin_va_list`.

Dependencies/integration: compares CIR’s abstract vararg ops with LLVM intrinsic form and OGCG’s explicit SysV x86_64 ABI expansion using `gp_offset`, `overflow_arg_area`, and `reg_save_area`. `stdarg_start` checks that the frontend builtin variant maps to the same CIR/LLVM primitive.

Risks/study notes: OGCG exposes real ABI mechanics; CIR intentionally hides them. This file is a good reference for how much ABI detail the CIR layer abstracts away today.
