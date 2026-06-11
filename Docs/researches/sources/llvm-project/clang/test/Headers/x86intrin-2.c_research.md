# Research: sources/llvm-project/clang/test/Headers/x86intrin-2.c

Source group: `group-005827-680b3f1c2f4b`
Grouped report: `Docs/researches/groups/group-005827-680b3f1c2f4b_research.md`

## `sources/llvm-project/clang/test/Headers/x86intrin-2.c`
Purpose: compile-only coverage that many intrinsics remain usable from the `<x86intrin.h>` meta-header under per-function `__target__` attributes. Important symbols: wrappers spanning MMX through AVX-512, BMI/BMI2/LZCNT, FMA/FMA4, RDRAND/RDSEED, AES, SHA, RTM, XOP, TBM, F16C, FSGSBASE, etc. Dependencies/config: both `i386` and `x86_64`, C and C++, optional `-flax-vector-conversions=none`, `-Wcast-qual`, expected no diagnostics. Integration role: checks header declarations, feature gating, and attribute-based availability without requiring TU-wide target features. Risk/study note: broad header API smoke test; it does not validate emitted instructions.
