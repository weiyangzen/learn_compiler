# Research: sources/linux/crypto/cast6_generic.c

## Purpose
Implements the generic CAST-256/CAST6 block cipher, including key expansion, forward/reverse quad rounds, and Crypto API registration.

## Important APIs/Data Structures
- Key schedule constants `Tm[24][8]` and `Tr[4][8]`.
- `W()`: forward octave used during key expansion.
- `__cast6_setkey()`, `__cast6_encrypt()`, `__cast6_decrypt()`.
- `Q()` / `QBAR()`: forward and reverse quad-round helpers.
- `struct cast6_ctx`: stores round rotation and masking subkeys.

## Control Flow
`__cast6_setkey()` accepts only key lengths divisible by four, zero-pads the input to 32 bytes, loads eight 32-bit words, and performs 12 iterations of two `W()` passes each. After each pair, it extracts four rotation subkeys and four masking subkeys into the context.

Encryption reads a 128-bit block and applies six forward `Q()` rounds followed by six reverse `QBAR()` rounds using the precomputed key schedule. Decryption reverses the key-order traversal while keeping the same `Q()`/`QBAR()` structure. The public wrappers adapt these core routines to Crypto API tfm callbacks.

## Dependencies
- Shared CAST S-box tables from `cast_common.c`.
- Crypto API block-cipher registration.

## Integration Points
- Exports low-level setkey/encrypt/decrypt helpers.
- Registered as `cast6` / `cast6-generic`.

## Risks
- Rejecting non-4-byte-aligned key lengths is local policy here; callers relying on arbitrary byte lengths will fail.
- Correctness depends on exact round ordering and key extraction placement, making maintenance brittle.

## Test/Build Signals
- Build/runtime activation comes from `crypto_register_alg()`.
- No embedded self-test path in this source.
