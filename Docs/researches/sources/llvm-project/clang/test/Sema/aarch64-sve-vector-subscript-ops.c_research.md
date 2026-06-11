# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-vector-subscript-ops.c

Source group: `group-006045-dde132916c0c`
Grouped report: `Docs/researches/groups/group-006045-dde132916c0c_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-vector-subscript-ops.c`

- Purpose: sema checks for SVE vector subscripting, especially index-type validation and `svbool_t` restrictions.
- Important symbols: single `subscript` function using all SVE vector categories.
- Configuration: same AArch64 `+sve` `clang_cc1 -verify` setup as other operator tests.
- Visible rules being locked in:
  - `svbool_t` cannot be subscripted at all, even with integer literal `0`.
  - Other SVE data vectors reject non-integer subscripts (`0.f`, `0.`) with the standard “array subscript is not an integer”.
  - By omission, integer-literal subscripting of non-`svbool_t` vectors is intended to be accepted by sema.
- Integration role: targeted regression test for Clang’s subscript semantics on sizeless SVE vector types.
- Risks/study notes:
  - This is one of the few files where the lack of an expected error on `vec[0]` is itself meaningful.
  - Coverage is intentionally narrow: it checks index typing, not bounds or value semantics.
