# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-vls-shift-ops.c

Source group: `group-005145-c571804d9776`
Grouped report: `Docs/researches/groups/group-005145-c571804d9776_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-vls-shift-ops.c`

- Purpose: fixed-length SVE counterpart to the scalable shift test, covering vector-vector and vector-scalar shift operators under `arm_sve_vector_bits(512)`.
- Important configuration: same VLS setup with `N 512` and `-mvscale-min=4 -mvscale-max=4`.
- Important symbols: `lshift_*` / `rshift_*` for signed and unsigned 8/16/32/64-bit fixed SVE vectors, plus `*_rsplat` and `*_lsplat` scalar-splat cases.
- Dependencies and lowering: fixed vectors cross the ABI via `llvm.vector.extract/insert`. Signed right shifts use `ashr`, unsigned use `lshr`, left shifts use `shl`. Small scalar shift counts (`i8`, `i16`) are explicitly extended to `i32`, splatted, then truncated back before shifting; unsigned cases use `zext`, signed cases use `sext`.
- Integration role: documents and locks down Clang’s fixed-length SVE shift lowering, including operand promotion details that are absent from the purely scalable test.
- Risks/study notes: like the scalable version, this is structural IR coverage only. It is useful for studying ABI conversion and scalar-promotion rules, but it does not validate out-of-range shift semantics or final AArch64 instruction choice.
