# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-inline-asm.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-inline-asm.c`
Purpose: Tests PPC64 inline-asm constraint lowering and operand formatting in LLVM IR.

Important symbols/configuration: Constraint families `wc`, `ww`, `ws`, and memory constraint `Z`; `%x` and `%y` operand modifiers; functions `test_wc_*`, `test_fmaxf`, `test_fmax`, `testZ`, `testZwOff`.

Dependencies: Inline asm lowering, PPC operand printers.

Integration role: Protects front-end mapping from GCC-style PPC asm constraints to LLVM asm strings and operand types.

Risks: Constraint semantics are target-specific and easy to regress in selection or printing. `testZwOff` also checks address expression materialization before asm use.

Study notes: `wc` is interesting because it is exercised with `_Bool`, `int`, and `unsigned char`, showing type-preserving IR call signatures.
