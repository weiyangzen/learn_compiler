# Research: sources/linux/crypto/serpent_generic.c

## Purpose
Implements the generic software Serpent block cipher. It contains the full key expansion logic, forward and inverse round transformations, and Crypto API registration for a 128-bit block cipher supporting keys up to 256 bits.

## Important APIs/data structures
The file uses `struct serpent_ctx` from `<crypto/serpent.h>` to store expanded round keys. Important entry points are `__serpent_setkey()`, `serpent_setkey()`, `__serpent_encrypt()`, `__serpent_decrypt()`, and the `srp_alg` registration descriptor. A large set of macros encode the Serpent S-box and linear transformation schedule compactly.

## Control flow
Key setup pads shorter user keys to the 256-bit Serpent schedule format, runs the prekey expansion and S-box based key schedule, and stores the round keys in context. Encryption loads a 16-byte block, applies the 32 Serpent rounds and linear transforms with round-key injection, and stores the ciphertext. Decryption performs the inverse round order and inverse linear transforms. Module init and exit register the generic implementation and export the core helpers for reuse.

## Dependencies
Depends on the generic cipher registration API, unaligned access helpers, basic rotation primitives, and the public Serpent context definition. The algorithm logic is local and does not rely on architecture-specific acceleration in this file.

## Integration points
This generic implementation can be selected directly as `serpent-generic` or used as a fallback when no accelerated provider is available. Other mode wrappers in the crypto subsystem can also consume it as a child block cipher.

## Risks
The implementation is macro-dense and round-heavy, which raises maintenance difficulty. Any mistake in key padding, round-key generation, or inverse transform ordering would break interoperability but may not be obvious in review. Generic software performance also trails optimized SIMD implementations, so deployments may care about provider selection.

## Test/build signals
Build signals are successful symbol export and cipher registration. Runtime validation should use published Serpent test vectors for multiple key sizes and should verify encrypt/decrypt symmetry across the generic provider name and alias.
