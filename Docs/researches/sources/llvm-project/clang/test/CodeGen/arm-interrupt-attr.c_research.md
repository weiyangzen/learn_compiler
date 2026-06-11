# Research: sources/llvm-project/clang/test/CodeGen/arm-interrupt-attr.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-interrupt-attr.c`
Purpose: validates `interrupt` attribute variants and their IR encoding. On AAPCS targets the functions should use `arm_aapcscc` plus an `"interrupt"` attribute whose value matches `"IRQ"`, `"FIQ"`, `"SWI"`, `"ABORT"`, or `"UNDEF"`; the APCS GNU case keeps its normal CC but still carries the attribute. Risk is ABI-dependent CC selection getting decoupled from attribute emission.
