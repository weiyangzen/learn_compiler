# Research: sources/llvm-project/clang/test/Sema/aarch64-sme2p2-instrinsics/acle_sme2p2_imm.cpp

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sme2p2-instrinsics/acle_sme2p2_imm.cpp`
- Purpose: broad immediate-range test matrix for SME2.2 MOP4 intrinsics over integer, floating, BF16, and multiple operand packings.
- Key symbols/config: `RUN` enables `+sme +sme2p2 +sme-mop4` plus datatype subfeatures `+sme-f16f16 +sme-i16i64 +sme-b16b16 +sme-f64f64`.
- Coverage: `svmop4a_*` and `svmop4s_*` over 1x1, 1x2, 2x1, 2x2 shapes and many type combinations; every case passes `-1` for ZA tile selection.
- Integration role: acts as a dense ABI-facing check that Clang’s generated builtin signatures/ranges for the MOP4 family are complete and type-specific.
- Risks/study notes: very repetitive, so omissions are easy to miss; note width-dependent ranges: many `za32` forms allow `[0,3]`, `za64` `[0,7]`, and `za16` `[0,1]`.
