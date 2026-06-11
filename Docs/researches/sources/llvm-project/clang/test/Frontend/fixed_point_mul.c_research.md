# Research: sources/llvm-project/clang/test/Frontend/fixed_point_mul.c

Source group: `group-005823-282577b468ae`
Grouped report: `Docs/researches/groups/group-005823-282577b468ae_research.md`

## `sources/llvm-project/clang/test/Frontend/fixed_point_mul.c`
- Purpose: IR regression test for fixed-point multiplication across signed/unsigned, integer/bool operands, and saturated forms.
- Important symbols: same structure as add/div files; functions like `smul_asaua`, `umul_usausauf`, `int_usauiusa`, `sat_usasusasi`.
- Dependencies/config: normal/padded unsigned modes; depends on `llvm.smul.fix.*`, `llvm.umul.fix.*`, and saturating variants.
- Integration role: verifies operand promotion, scale propagation into multiplication intrinsics, and correct store-back conversion for result types.
- Risks: padded unsigned mode changes both intrinsic family and scale constant, so these checks are coupled tightly to representation policy.
- Study notes: compare `sa * usa` with `usa * usa`; the first still uses signed multiply in common promoted type, while pure unsigned cases switch to unsigned intrinsics in `SIGNED` mode.
