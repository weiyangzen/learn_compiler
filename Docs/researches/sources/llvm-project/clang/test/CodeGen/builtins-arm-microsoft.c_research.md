# Research: sources/llvm-project/clang/test/CodeGen/builtins-arm-microsoft.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-arm-microsoft.c`
ARM ACLE hint builtin test compiled in both Windows/MSVC-compat and EABI modes. It confirms `__yield/__wfe/__wfi/__sev/__sevl` from `<arm_acle.h>` normalize to the same `llvm.arm.hint` opcodes regardless of ABI spelling environment.
