# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ext.c

Source group: `group-005128-5129a7f6cb7c`
Grouped report: `Docs/researches/groups/group-005128-5129a7f6cb7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ext.c`
- Purpose: tests `svext_*`, the vector extract/concatenate builtin, across integer, float, and `bf16` element types.
- Important symbols/config: immediate offsets are hard-coded per function and cover both zero and maximal-looking boundary values for each element width (`255/127/63/31`); `-fclang-abi-compat=latest` is enabled.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.ext.*`; `bf16` case expects an implicit-declaration warning for `svext_bf16`.
- Integration role: checks that Clang forwards the immediate directly into the `ext` intrinsic for each lane width and preserves type-specific intrinsic selection.
- Risks: immediate interpretation is central here; if frontend validation/range normalization changes, these constants could expose different behavior; `bf16` again mixes availability and lowering expectations.
- Study notes: the chosen immediates strongly suggest the operand is encoded in bytes or element-size-scaled units at the IR boundary, making this file useful for studying immediate semantics across element widths.
