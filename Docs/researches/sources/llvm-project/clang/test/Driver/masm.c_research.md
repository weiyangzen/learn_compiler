# Research: sources/llvm-project/clang/test/Driver/masm.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/masm.c`
Purpose: tests `-masm=intel|att` for x86 C compilation, invalid-value diagnostics, target-specific unused warnings on ARM, and `clang-cl` behavior. Important detail: `clang-cl /FA` gets `-x86-asm-syntax=intel` but not `-inline-asm=intel`. Integration role: locks assembly syntax selection behavior across driver modes. Study note: C/inline-asm handling differs from standalone assembly.
