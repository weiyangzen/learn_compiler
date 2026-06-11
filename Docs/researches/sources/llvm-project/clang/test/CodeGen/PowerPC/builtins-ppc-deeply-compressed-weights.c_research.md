# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-deeply-compressed-weights.c

Source group: `group-005170-a01089ad98dd`
Grouped report: `Docs/researches/groups/group-005170-a01089ad98dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-deeply-compressed-weights.c`
Purpose: Exercises newer PowerPC future-vector builtins for decompression/unpack operations related to compressed weights and low-precision expansion.

Important symbols/configuration: Global vectors `vuca`/`vucb` feed wrappers like `vec_uncompresshn/ln/hb/lb/hh/lh`, `vec_unpack_hsn_to_byte`, `vec_unpack_lsn_to_byte`, `vec_unpack_int4_to_bf16`, `vec_unpack_int8_to_bf16`, `vec_unpack_int4_to_fp32`, and `vec_unpack_int8_to_fp32`. The checks expect exact intrinsic names such as `@llvm.ppc.altivec.vucmprhn` and `@llvm.ppc.altivec.vupkint4tobf16`, with immediate operands preserved.

Dependencies: Requires `<altivec.h>` plus target features `+future-vector +vsx +isa-future-instructions`. This is explicitly PowerPC-target registered and marked “AI Assisted.”

Integration role: The file validates Clang’s front-end exposure of emerging vector builtins and their lowering to dedicated LLVM intrinsics. Immediate arguments are part of the contract, so this is also guarding operand encoding choices.

Risks: The checks are generated at alloca-heavy `-O0` style IR, so they may be sensitive to frontend temporary handling. Immediate arguments like `2`, `1`, `5`, `3` are accepted here, but the file does not probe invalid ranges or semantic distinctions between format selectors.

Study notes: This is a pure intrinsic-mapping test for new ISA surface area. The naming pattern is informative: `vucmpr*` covers uncompress variants, while `vupk*` covers unpack into bf16/fp32 destinations encoded as vector byte-shaped IR values.
