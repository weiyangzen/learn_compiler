# Research: sources/llvm-project/clang/lib/Headers/movrs_avx10_2intrin.h

Source group: `group-004937-4038a1dafe65`
Grouped report: `Docs/researches/groups/group-004937-4038a1dafe65_research.md`

## `sources/llvm-project/clang/lib/Headers/movrs_avx10_2intrin.h`
128-bit and 256-bit AVX10.2 MOVRS companion to the 512-bit header. It defines separate 128/256 default attributes and exposes `_mm/_mm256_loadrs_epi8/16/32/64` with masked and mask-zero forms, built from `vmovrs*128/256` plus width-specific select builtins. Integration role is the same ISA binding at smaller vector widths for x86_64. Study note: this file and the 512-bit version show Clang’s consistent intrinsic pattern: raw load builtin for the unmasked form, select builtin layered on top for masked APIs.
