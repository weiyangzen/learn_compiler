# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/vector-compat.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/vector-compat.c`
Purpose: Equality-result coverage for ordinary Altivec vectors in GCC compatibility mode.

Important symbols/configuration: Same shape family as `vector-compat-ternary.c`, but functions return the vector result of `a == b`; `mixed` and `xl` error here, `gcc` succeeds.

Dependencies: Generic vector integer/FP compare lowering to `<N x i1>` then sign-extension.

Integration role: Confirms mode-specific interpretation of vector comparisons as vector-valued expressions.

Risks: Mode behavior is inverted relative to the ternary tests, so this file prevents accidental unification of incompatible semantics.

Study notes: `vector float` and `vector double` compare via `fcmp oeq`, then sign-extend into integer vector masks.
