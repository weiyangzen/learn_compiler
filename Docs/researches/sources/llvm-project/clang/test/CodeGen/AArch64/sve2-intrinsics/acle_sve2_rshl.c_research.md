# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_rshl.c

Source group: `group-005154-4c4d98dffb90`
Grouped report: `Docs/researches/groups/group-005154-4c4d98dffb90_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_rshl.c`
- Purpose: Exercises SVE2 `svrshl` rounding shift-left/right-by-vector intrinsics for signed and unsigned data, including predicated `_z/_m/_x` forms and scalar-count `_n_` helpers.
- Important symbols/config: same `SVE_ACLE_FUNC` overloaded-form harness and four `RUN` variants as other SVE2 ACLE tests; functions are named systematically by signedness, lane width, predication mode, and scalar-vs-vector shift count.
- Lowering details: signed data uses `llvm.aarch64.sve.srshl.*`, unsigned data uses `llvm.aarch64.sve.urshl.*`; `_z` adds zeroing `select`; `_n_` forms splat scalar shift counts; `_x` forms deliberately switch to `.u` intrinsic variants (`srshl.u` / `urshl.u`), which is the main backend distinction this file guards.
- Dependencies/integration role: validates Clang’s ACLE-to-LLVM mapping for a type-sensitive instruction where unsigned payloads still consume signed shift-count vectors in source signatures.
- Risks/study notes: file is dense but highly patterned; the `_x` `.u` intrinsic selection is the most failure-prone detail to track; it does not test invalid immediates/diagnostics or emitted assembly.
