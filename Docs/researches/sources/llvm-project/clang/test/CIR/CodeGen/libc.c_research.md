# Research: sources/llvm-project/clang/test/CIR/CodeGen/libc.c

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/libc.c`
- Purpose: placeholder coverage for libc-like builtins and math simplifications in CIR.
- Important symbols/configuration: `memcpy`, `memmove`, `memset` remain plain calls; `fabs`/`fabsf` become `cir.fabs`; `abs`/`labs`/`llabs` become `cir.abs` and `llvm.abs.*`; `-fwrapv` flips `min_is_poison`.
- Dependencies/integration: maps selected library calls to CIR/LLVM intrinsics while leaving others as ordinary calls until dedicated CIR libc ops exist.
- Risks/study notes: the key semantic toggle is poison behavior for signed absolute value; the test explicitly documents current “placeholder” status for memory routines.
