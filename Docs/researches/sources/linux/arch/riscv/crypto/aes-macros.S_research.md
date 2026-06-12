# Research: sources/linux/arch/riscv/crypto/aes-macros.S

## Purpose
This file factors out reusable assembly macros for RISC-V vector AES operations so the ECB/CBC/CTS, CTR, and XTS implementations can share key-loading and round logic.

## Important APIs/data structures
The core macros are `aes_begin`, `aes_encrypt`, `aes_decrypt`, and `aes_crypt`. `aes_begin` loads the expanded round keys from a `crypto_aes_ctx`-compatible layout and dispatches by key length to AES-128, AES-192, or AES-256 code paths. The round macros encode the exact `vaesz`, `vaesem`, `vaesef`, `vaesdm`, and `vaesdf` sequences.

## Control flow
Macro expansion control flow is compile-time, but the generated code branches at runtime on key length. `aes_begin` prepares vector state and loads just the number of round keys needed before branching to the proper block-mode routine label.

## Dependencies
It depends on RV64 vector AES support (`Zvkned`) and on all consumers using the same expanded-key layout produced by the generic AES helpers in C.

## Integration points
`aes-riscv64-zvkned.S`, `aes-riscv64-zvkned-zvkb.S`, and `aes-riscv64-zvkned-zvbb-zvkg.S` all include this file and build their mode-specific routines on top of these macros.

## Risks
Macro files centralize correctness. A bug here affects every AES mode at once. The macros also assume a very specific key schedule memory layout and vector register allocation strategy, so drift in the C key-expansion side would be dangerous.

## Test/build signals
Signals are successful assembly of all AES mode files and correct encryption/decryption behavior across 128/192/256-bit keys in every registered mode.
