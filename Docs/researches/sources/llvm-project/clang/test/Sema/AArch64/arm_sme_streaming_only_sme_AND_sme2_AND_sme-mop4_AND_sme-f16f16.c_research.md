# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-mop4_AND_sme-f16f16.c

Source group: `group-006032-7078883b560c`
Grouped report: `Docs/researches/groups/group-006032-7078883b560c_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_only_sme_AND_sme2_AND_sme-mop4_AND_sme-f16f16.c`
This is the FP16 analogue of the previous file, validating that ZA16 `mop4` FP16 forms are streaming-only when `+sme-f16f16` is enabled. Important symbols are the explicit `svmop4a_*_za16_f16_f16` and `svmop4s_*_za16_f16_f16` spellings plus overloaded `svmop4a_za16`/`svmop4s_za16`. The test structure is minimal but intentional: `test()` and `test_streaming_compatible()` must fail, `test_streaming()` must pass. Dependencies are `arm_sme.h` and Clang attribute parsing for ZA/streaming annotations. Study note: this file is best read as feature-bit partition coverage rather than unique semantic logic.
