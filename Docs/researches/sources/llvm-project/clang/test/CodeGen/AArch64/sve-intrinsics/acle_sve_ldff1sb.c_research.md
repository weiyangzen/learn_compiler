# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ldff1sb.c

Source group: `group-005131-149fad2c0d5a`
Grouped report: `Docs/researches/groups/group-005131-149fad2c0d5a_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ldff1sb.c`
- Purpose: verifies sign-extending first-fault byte loads `svldff1sb*`, both contiguous and gather forms, lower as byte loads followed by explicit IR sign extension.
- Important symbols/configuration: standard overloaded/non-overloaded `SVE_ACLE_FUNC` harness; no SME attribute logic here.
- Lowering pattern: every function checks `ldff1` of `i8` lanes first, then `sext` to the wider result type (`i16/i32/i64`); `vnum` variants use typed `getelementptr`; gather variants use `scalar.offset`, `sxtw`, `uxtw`, or `index` forms returning `i8`, then sign-extend.
- Type surface: destination vectors are signed or unsigned wider integer types, but the IR still uses `sext`; that reflects ACLE’s “signed byte source, widened element result” semantics rather than final signedness of the container type.
- Integration role: complements `ldff1.c` by testing the implicit widening semantics that Clang must synthesize around raw load intrinsics, especially for gather addressing modes where both address selection and element extension matter.
- Risks/study notes: easy bug class is choosing zero-extension or a wider load intrinsic instead of `i8` + `sext`; another is mixing up `_offset_*` and `_index_*` naming families because the ACLE spellings are dense.
