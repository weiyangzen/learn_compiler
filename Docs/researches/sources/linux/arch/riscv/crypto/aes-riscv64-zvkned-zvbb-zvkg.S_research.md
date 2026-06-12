# Research: sources/linux/arch/riscv/crypto/aes-riscv64-zvkned-zvbb-zvkg.S

## Purpose
This assembly file implements the AES-XTS data path using RISC-V vector AES instructions plus vector bit-manipulation and GCM/GMAC finite-field multiplication support.

## Important APIs/data structures
It exports `aes_xts_encrypt_zvkned_zvbb_zvkg` and `aes_xts_decrypt_zvkned_zvbb_zvkg`. Internal macros such as `xts_init`, `load_x`, and `__aes_xts_crypt` prepare tweak sequences, use `vgmul` on bit-reversed values to advance tweaks in GF(2^128), and handle the main block loop plus ciphertext stealing.

## Control flow
The routine loads round keys via `aes_begin`, derives one or more tweaks from the caller-provided tweak block, processes as many full blocks as fit the current vector length, then either stores the next tweak back or enters a ciphertext-stealing tail path. The implementation explicitly manages vector-length behavior so each main-loop iteration uses a stable tweak multiplier size.

## Dependencies
It depends on RV64, vector support with `VLEN >= 128 && VLEN < 2048`, `Zvkned`, `Zvbb`, `Zvkg`, and the shared macros in `aes-macros.S`.

## Integration points
`aes-riscv64-glue.c` uses these entry points for the `xts(aes)` skcipher after encrypting the IV with the tweak key and arranging tail handling around scatterlist walks.

## Risks
XTS is inherently subtle because tweak evolution and ciphertext stealing must exactly match the spec. This implementation also has an explicit `VLEN < 2048` limitation and relies on bit-reversal tricks around `vgmul`, so portability across future vector lengths needs care.

## Test/build signals
Signals are successful assembly with the required extensions and passing XTS test vectors, especially for partial final sectors and varying vector lengths.
