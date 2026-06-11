# Research: sources/llvm-project/clang/test/Frontend/fixed_point_shift.c

Source group: `group-005823-282577b468ae`
Grouped report: `Docs/researches/groups/group-005823-282577b468ae_research.md`

## `sources/llvm-project/clang/test/Frontend/fixed_point_shift.c`
- Purpose: IR regression coverage for left/right shifts on signed, unsigned, and saturated fixed-point values.
- Important symbols: signed/unsigned `_Accum` and `_Fract` globals, saturated variants, and functions grouped as `sleft_*`, `uleft_*`, `sright_*`, `uright_*`, `satleft_*`.
- Dependencies/config: normal vs padded unsigned modes; saturation uses `llvm.sshl.sat.*` or `llvm.ushl.sat.*`.
- Integration role: checks that shifts are treated largely as raw integer bit shifts on storage values, with signedness deciding `ashr` vs `lshr`, and saturation only on left shifts for `_Sat` types.
- Risks: exact truncation of shift counts to operand width is asserted for narrow types; backend canonicalization could alter shape.
- Study notes: this file is intentionally low-level: unlike arithmetic ops, no scale alignment happens before shifting.
