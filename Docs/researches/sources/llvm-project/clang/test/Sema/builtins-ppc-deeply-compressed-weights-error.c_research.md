# Research: sources/llvm-project/clang/test/Sema/builtins-ppc-deeply-compressed-weights-error.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-ppc-deeply-compressed-weights-error.c`
Purpose: negative semantic coverage for Altivec helper APIs related to deeply compressed weights. It includes `<altivec.h>` and tests both C wrapper overload typing (`vec_uncompresshn`, `vec_unpack_hsn_to_byte`) and builtin-backed immediate constraints for unpack helpers such as `vec_unpack_int4_to_bf16` and `vec_unpack_int8_to_fp32`. Integration role: ensures header-layer wrappers surface clear frontend diagnostics and notes. Study note: many diagnostics are anchored in `altivec.h` parameter notes, so this file is also a header UX test.
