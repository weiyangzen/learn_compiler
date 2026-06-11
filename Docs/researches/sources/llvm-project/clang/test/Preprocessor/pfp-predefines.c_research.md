# Research: sources/llvm-project/clang/test/Preprocessor/pfp-predefines.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/pfp-predefines.c`
Purpose: checks predefined macros for experimental pointer-field-protection ABI modes on AArch64 Linux. Important config is `-fexperimental-pointer-field-protection-abi` and optional `-fexperimental-pointer-field-protection-tagged`. Integration role: validates `__POINTER_FIELD_PROTECTION_ABI__` and `__POINTER_FIELD_PROTECTION_TAGGED__`. Study note: this is ABI/toolchain feature-gating coverage.
