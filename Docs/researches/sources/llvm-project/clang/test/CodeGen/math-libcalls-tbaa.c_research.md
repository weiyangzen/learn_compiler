# Research: sources/llvm-project/clang/test/CodeGen/math-libcalls-tbaa.c

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/math-libcalls-tbaa.c`
Purpose: checks when Clang attaches integer TBAA metadata to FP math libcalls on AArch64, under both legacy and new struct-path TBAA formats. Positive cases are `expf`, `__builtin_expf`, and `remainder`; negative cases are `fabs` lowered to an LLVM intrinsic, `frexp` with an `int *` out-parameter, `sincos` as a plain library call not recognized by builtin handling, and `cacoshf` returning complex values. Integration role: this is a frontend alias-analysis metadata policy test, ensuring only errno-relevant builtin libcalls get the extra `int` TBAA tag. Study note: the paired `NONEWSTRUCTPATHTBAA`/`NEWSTRUCTPATHTBAA` checks make the metadata-format transition explicit without changing the underlying policy.
