# Research: sources/llvm-project/clang/lib/Headers/lsxintrin.h

Source group: `group-004937-4038a1dafe65`
Grouped report: `Docs/researches/groups/group-004937-4038a1dafe65_research.md`

## `sources/llvm-project/clang/lib/Headers/lsxintrin.h`
Large LoongArch LSX intrinsic surface, enabled only under `__loongarch_sx`. It defines a full family of 128-bit vector typedefs (`v16i8`, `v8i16`, `v4i32`, `v2i64`, float/double variants, plus `__m128i/__m128/__m128d`) and then maps hundreds of LSX operations to Clang builtins using either always-inline wrappers or macros for immediate forms. Naming is systematic: operation + lane width + signedness/immediates, with casts bridging public vector types to builtin operand types. Integration role is a public ISA binding layer from C/C++ source to LLVM/Clang LSX builtins; primary risks are target-feature dependence, immediate-range correctness being mostly implicit in builtin selection/comments, and maintenance burden due to volume. Study note: learn the header by categories visible here: shifts/bit ops, arithmetic/saturating ops, compare/select/shuffle, load-store/insert-extract, widening/narrowing, floating-point conversions/compare, and optional `__loongarch_frecipe` extensions.
