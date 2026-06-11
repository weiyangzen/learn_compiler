# Research: sources/llvm-project/clang/test/CodeGen/arm-microsoft-intrinsics.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-microsoft-intrinsics.c`
Purpose: verifies MSVC-style ARM builtin names are recognized only on the Windows/MS-compatibility target surface. `__ldrexd` and `_Move{To,From}Coprocessor{,2}` lower to LLVM intrinsics on `thumbv7-windows`, while the ARM EABI build is expected to error on undeclared functions. Risk is accidental exposure of Windows-only builtin names to non-Windows ARM environments.
