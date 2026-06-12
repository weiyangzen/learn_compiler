# Research: sources/linux/arch/riscv/crypto/aes-riscv64-zvkned-zvkb.S

## Purpose
This file implements the AES-CTR keystream path using vector AES plus vector bit-manipulation support for counter-word byte-order handling.

## Important APIs/data structures
It exports `aes_ctr32_crypt_zvkned_zvkb`. The central macro `aes_ctr32_crypt` expands into the loop that splats the IV, synthesizes incrementing 32-bit counters across blocks, encrypts them, XORs the keystream with input bytes, and writes back the updated IV.

## Control flow
After `aes_begin` loads the round keys, the routine computes the number of blocks, isolates the counter word with a byte mask, converts it between big-endian and little-endian as needed, processes blocks in vector batches, and stores the next counter state back into the caller’s IV buffer.

## Dependencies
It depends on RV64 vector AES (`Zvkned`), vector crypto bit manipulation (`Zvkb`), and the shared AES macros.

## Integration points
The C glue calls this helper for `ctr(aes)`, while handling the one case this assembly does not: overflow of the low 32-bit counter word across the request span.

## Risks
CTR mode is highly sensitive to counter construction. Endianness handling and IV update semantics must exactly match the Linux crypto API contract. The explicit reliance on the C glue for overflow splitting is a notable interface dependency.

## Test/build signals
Signals include correct CTR test vectors, proper IV advancement across calls, and correct behavior around counter wrap boundaries when combined with the glue layer.
