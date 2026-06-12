# Research: sources/linux/crypto/seqiv.c

## Purpose
Implements the `seqiv` generator template for AEAD algorithms. It derives an IV from a sequence number by XORing it with a per-transform salt, stores that IV into the packet, and delegates the actual encrypt/decrypt operation to a child AEAD.

## Important APIs/data structures
The file operates on `struct aead_geniv_ctx` provided by the generic geniv infrastructure. Key routines are `seqiv_aead_encrypt()`, `seqiv_aead_decrypt()`, `seqiv_aead_encrypt_complete2()`, and `seqiv_aead_create()`. It uses an embedded child `aead_request` from the caller's request context and copies IV bytes with scatterwalk helpers.

## Control flow
Template creation enforces an 8-byte IV size and wires the generated instance to the standard geniv init/exit hooks. On encrypt, the wrapper may first copy source to destination SGs if they differ, handles an unaligned IV by duplicating it temporarily, XORs the sequence number with the salt, writes the resulting IV into the associated-data region, and calls the child encrypt operation over the payload excluding the explicit IV bytes. Decrypt reads the explicit IV back out of the source SG, sets up the child request with payload length reduced by the IV size, and delegates the AEAD operation.

## Dependencies
Depends on the internal geniv template layer, public scatterwalk helpers, and the AEAD request API. It assumes child AEAD algorithms accept an 8-byte IV and that the packet format reserves explicit IV bytes ahead of the ciphertext.

## Integration points
This template is typically used with sequence-numbered protocols on top of CTR-like modes. It composes with arbitrary child AEAD algorithms that meet the IV-size requirement and lets higher-level networking code offload IV derivation into the Crypto API rather than doing it manually in protocol code.

## Risks
The explicit-IV packet layout is delicate because the wrapper changes both associated-data length and payload length seen by the child. Alignment handling is another subtle point: the code allocates a duplicate IV buffer when necessary and must copy the final IV back on completion. Misuse with children that do not truly expect seqiv semantics would cause wire-format incompatibility.

## Test/build signals
Build success requires clean registration of the template and geniv hooks. Runtime validation should cover in-place and out-of-place encryption, unaligned IV buffers, correct explicit-IV insertion/removal, and successful round-trip decryption when sequence number, salt, and packet layout all agree.
