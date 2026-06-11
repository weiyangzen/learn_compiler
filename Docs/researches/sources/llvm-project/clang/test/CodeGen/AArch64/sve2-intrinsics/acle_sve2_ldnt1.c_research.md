# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_ldnt1.c

Source group: `group-005148-1da297d25f3e`
Grouped report: `Docs/researches/groups/group-005148-1da297d25f3e_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_ldnt1.c`
- Purpose: extensive CodeGen coverage for SVE2 non-temporal gather loads `svldnt1*`, spanning scalar-base vector-address forms, pointer-plus-offset/index forms, signed/unsigned offset/index vectors, and integer/float element types.
- Important symbols/configuration: uses the same `SVE_ACLE_FUNC` overloaded-form harness but omits `-fclang-abi-compat=latest` in `RUN` lines; all tests require `+sve +sve2` and verify exact LLVM gather intrinsic selection.
- Lowering patterns: vector-base forms use `llvm.aarch64.sve.ldnt1.gather.scalar.offset.*` with an immediate byte offset; pointer-plus-vector-offset/index forms use `llvm.aarch64.sve.ldnt1.gather.*.p0`; 32-bit unsigned offsets specifically lower through `uxtw` forms; `svbool_t` is narrowed with `convert.from.svbool` according to lane width.
- Addressing-mode detail: `_offset_*` variants pass raw byte offsets; `_index_*` scalar-base variants scale the scalar index in IR with `shl` (`<< 2` for 32-bit elements, `<< 3` for 64-bit elements) before calling the scalar-offset intrinsic; vector index variants use dedicated `.index` gather intrinsics instead.
- Integration role: this file is one of the more ABI/tooling-relevant tests because it validates pointer typing, address-mode selection, element-size scaling, and the distinction between byte-offset and element-index semantics.
- Risks/study notes: address interpretation is the key hazard here. The test matrix shows that similar ACLE names can map to materially different LLVM intrinsics (`scalar.offset`, `offset`, `index`, `uxtw`), so regressions in scaling or extension behavior would be subtle without this explicit coverage.
