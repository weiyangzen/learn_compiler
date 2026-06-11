# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/vector-compat-ternary.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/vector-compat-ternary.c`
Purpose: Ternary-condition coverage for ordinary Altivec vectors (`vector unsigned char`, `vector float`, etc.).

Important symbols/configuration: Functions `ui8`, `si8`, `ui16`, `si16`, `ui32`, `si32`, `si64`, `f32`, `f64`; `mixed` and `xl` accept scalarization through PPC predicate intrinsics, `gcc` rejects.

Dependencies: Altivec compare-predicate intrinsics and VSX double compare predicate for `vector double`.

Integration role: Documents source-compat semantics when vector comparisons are used where a scalar boolean is required.

Risks: Floating-point vector comparisons use dedicated predicate intrinsics, not generic `fcmp` reduction, so backend naming/selection changes matter.

Study notes: This is the non-bool/non-pixel analogue of `vector-compat-pixel-bool-ternary.c`.
