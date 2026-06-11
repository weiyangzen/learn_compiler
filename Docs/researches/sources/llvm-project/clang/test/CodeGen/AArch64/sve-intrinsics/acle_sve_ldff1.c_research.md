# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ldff1.c

Source group: `group-005131-149fad2c0d5a`
Grouped report: `Docs/researches/groups/group-005131-149fad2c0d5a_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ldff1.c`
- Purpose: large codegen test for first-fault loads `svldff1*`, including plain contiguous loads, `vnum` addressing, and a broad set of gather forms lowered to `@llvm.aarch64.sve.ldff1.*`.
- Important symbols/configuration: `SVE_ACLE_FUNC` again toggles overloaded ACLE names; `RUN` lines cover C/C++ and overloaded forms, but unlike the `ld2/3/4` files there is no SME `MODE_ATTR` path here.
- Coverage breadth: scalar contiguous loads for integer/FP/`mfloat8`/`bfloat16`; `vnum` variants using typed `getelementptr`; gather variants for scalar-base vectors (`_u32base`, `_u64base`), signed/unsigned offsets, signed/unsigned indices, scalar byte offsets, and scalar element indices.
- Lowering details: lane-width-specific predicate narrowing is checked throughout; gather lowering distinguishes `scalar.offset`, `sxtw`, `uxtw`, and plain `index` intrinsics; scalar index forms explicitly check Clang inserts `shl` by element size (`2` for 32-bit, `3` for 64-bit) before calling the scalar-offset intrinsic.
- Integration role: this is a high-value frontend contract test because `ldff1` has many overload families and addressing modes; it ensures ACLE name resolution, type-driven intrinsic selection, and scaling semantics match the AArch64 SVE LLVM intrinsic surface.
- Risks/study notes: this file is the most failure-prone in the set because small lowering bugs can select the wrong gather intrinsic or omit scaling; when studying, group functions by addressing mode rather than reading linearly.
