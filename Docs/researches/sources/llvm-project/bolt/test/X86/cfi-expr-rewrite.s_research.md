# Research: sources/llvm-project/bolt/test/X86/cfi-expr-rewrite.s

## Purpose
This test checks that BOLT can parse, store, and rewrite DWARF CFI expression instructions while preserving their meaning in `.eh_frame`.

## Important APIs/Data Structures
Important symbols are `main` and `blake2b_compress_avx2`. The critical CFI data includes `.cfi_escape` encodings for `DW_CFA_expression` on `RBP` and `DW_CFA_def_cfa_expression`, plus later `.cfi_def_cfa` updates.

## Control Flow
`main` calls `blake2b_compress_avx2`. The callee performs stack realignment through `%r10`, saves `%rbp`, executes a long AVX2 body, restores `%rsp` through `%r10`, and returns.

## Dependencies
The test depends on `llvm-mc`, `%clang`, `llvm-bolt`, `llvm-dwarfdump --eh-frame`, and `FileCheck`.

## Integration Points
It exercises BOLT's CFI parser, in-memory representation of DWARF expression operands, and `.eh_frame` writer.

## Risks
CFI expression byte streams are easy to preserve syntactically but rewrite incorrectly after code movement. Bad CFA expressions can break stack unwinding in optimized binaries.

## Test/Build Signals
`llvm-dwarfdump --eh-frame` must show the expected sequence: CFA on `R10`, `DW_CFA_expression: RBP DW_OP_breg6`, `DW_CFA_def_cfa_expression`, a long advance, and final CFA restoration to `RSP +8`.

