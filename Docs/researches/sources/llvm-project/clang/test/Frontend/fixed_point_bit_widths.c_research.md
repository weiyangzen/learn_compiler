# Research: sources/llvm-project/clang/test/Frontend/fixed_point_bit_widths.c

Source group: `group-005823-282577b468ae`
Grouped report: `Docs/researches/groups/group-005823-282577b468ae_research.md`

## `sources/llvm-project/clang/test/Frontend/fixed_point_bit_widths.c`
- Purpose: ABI-facing size/alignment test for all primary, aliased, and saturated fixed-point types.
- Important symbols: `size_*` and `align_*` globals for signed/unsigned `_Accum` and `_Fract` families, with and without `_Sat`.
- Dependencies/config: `clang -S -emit-llvm` across several targets (`x86_64`, PS4 triple, `ppc64`), checked via emitted integer constants.
- Integration role: locks down storage width and alignment assumptions that later IR tests depend on.
- Risks: any target-specific ABI change, or a frontend decision to vary widths by target, will invalidate large blocks of expectations.
- Study notes: visible mapping is 2/4/8 bytes for `_Accum` and 1/2/4 bytes for `_Fract`; `_Sat` does not change size/alignment here.
