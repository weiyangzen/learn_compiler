# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-aes-acceleration.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-aes-acceleration.c`
Purpose: builtin-to-intrinsic coverage for future PowerPC AES and Galois-field operations; important symbols are paired-vector builtins like `__builtin_aes128_encrypt_paired`, `...decrypt_paired`, `...genlastkey_paired`, plus `__builtin_galois_field_mult[_gcm/_xts]`, all checked against `llvm.ppc.aes.*` and `llvm.ppc.galois.field.mult` with mode immediates `0/1/2`; integration role is defining frontend lowering for new crypto builtins; risk/study note: the file checks intrinsic selection and mode encoding, not feature gating or runtime semantics.
