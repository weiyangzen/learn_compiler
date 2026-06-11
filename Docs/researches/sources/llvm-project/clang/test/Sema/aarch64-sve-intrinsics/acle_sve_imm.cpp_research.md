# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_imm.cpp

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_imm.cpp`
- Purpose: comprehensive SVE immediate-operand diagnostics test, including overloaded and non-overloaded ACLE spellings.
- Key symbols/config: `SVE_ACLE_FUNC` macro abstracts the two naming modes; `RUN` repeats with and without `SVE_OVERLOADED_FORMS`.
- Coverage: range checks for `svext`, `svget{2,3,4}`, `svset{2,3,4}`, `svtmad`, prefetch ops (`svprf*`), saturating inc/dec families, constant-integer enforcement, arity notes for zero-arg intrinsics, and enum type checking between `svpattern` and `svprfop`.
- Integration role: central regression suite for Clang’s immediate-argument validator on classic SVE intrinsics and macro overload plumbing.
- Risks/study notes: many diagnostics are regex-based to tolerate wrapped negative values; this file is a good index of which immediates are semantic enums versus raw integers.
