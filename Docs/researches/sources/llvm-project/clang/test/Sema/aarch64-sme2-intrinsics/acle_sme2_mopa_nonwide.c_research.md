# Research: sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_mopa_nonwide.c

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_mopa_nonwide.c`
- Purpose: checks non-wide SME2 MOPA/MOPS BF16/F16 intrinsics for missing-feature diagnostics and tile immediate validation.
- Key symbols/config: `RUN` only enables `+sme`, intentionally omitting `sme-b16b16` and `sme-f16f16`; intrinsics under test are `svmopa_za16_*_m` and `svmops_za16_*_m`.
- Dependencies: `<arm_sme.h>` plus streaming/ZA function attributes.
- Integration role: proves Clang gates these builtins on the exact feature set and enforces `za16` tile index range `[0,1]`.
- Risks/study notes: the `-1` cases intentionally surface as `18446744073709551615`, so diagnostics depend on unsigned immediate normalization.
