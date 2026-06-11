# Research: sources/llvm-project/clang/test/Driver/apple-kext-mkernel.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/apple-kext-mkernel.c`
Purpose: checks `-mkernel` behavior for x86 and ARM on Darwin: disabling red zone, forcing `-fno-rtti`, handling `-fno-builtin`, suppressing `-fcommon`, and enabling ARM target features like `+long-calls` and `+strict-align`. Integration role: ABI/policy coverage for kernel-style builds. Risk is that target-feature checks are order-sensitive and ARM section comments are a bit dense.
