# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-struct-onefloat.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-struct-onefloat.c`
Purpose: Checks ABI coercion for structs and nested structs containing exactly one float or double.

Important symbols/configuration: `Sf`, `Sd`, `SSf`, `SSd`; `bar` receives them, `foo` builds and passes them.

Dependencies: None beyond aggregate ABI lowering.

Integration role: Guards the “single FP member passed in FP register/inreg” behavior, even through one level of nesting.

Risks: Nested-wrapper classification can regress if flattening rules change.

Study notes: The callee stores `*.coerce` scalars back into stack allocas, making the coercion model explicit.
