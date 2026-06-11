# Research: sources/llvm-project/clang/test/CodeGen/math-builtins-long.c

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/math-builtins-long.c`
Purpose: very broad long-double builtin lowering test across four long-double ABIs: x86 `x86_fp80`, PPC `ppc_fp128`, x86 `fp128` via `-mlong-double-128`, and PPC IEEE `fp128` via `-mabi=ieeelongdouble`. `foo()` calls dozens of `__builtin_*l` entry points, checking when Clang uses LLVM intrinsics (`fabs`, `copysign`, `frexp`, `modf`, rounding ops) versus target-specific libcalls (`fmodl`, `atan2f128`, `nanf128`, etc.). Integration role: it is a matrix test for type lowering, builtin selection, and target libc naming conventions. Risk: extremely high maintenance cost because a change in any one builtin policy or ABI naming rule can affect many checks.
