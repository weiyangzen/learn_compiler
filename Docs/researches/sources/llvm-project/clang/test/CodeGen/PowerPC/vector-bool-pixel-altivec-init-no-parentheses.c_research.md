# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/vector-bool-pixel-altivec-init-no-parentheses.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/vector-bool-pixel-altivec-init-no-parentheses.c`
Purpose: Tests Altivec source-compat mode behavior for vector-bool/pixel scalar casts without parenthesized scalar expressions.

Important symbols/configuration: Globals for `vector bool {char,short,int,long long}` and `vector pixel`; function `test_vector_bool_pixel_init_no_parentheses`. Modes: `mixed`, `gcc`, `xl`.

Dependencies: Altivec/VSX enabled, front-end parsing/semantics for `-faltivec-src-compat=*`.

Integration role: Locks down compatibility-mode differences: `mixed`/`gcc` reject these conversions; `xl` accepts and splats/builds vectors.

Risks: This is mostly semantic-mode coverage, so parser/semantic changes can break it even if IR backend is unchanged.

Study notes: The “no parentheses” distinction matters: the scalar is written as a plain cast target, not `(vector T)(expr)`.
