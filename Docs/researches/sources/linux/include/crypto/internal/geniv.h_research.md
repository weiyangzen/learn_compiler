# Research: sources/linux/include/crypto/internal/geniv.h

## Purpose
This header supports AEAD generated-IV templates, providing context and lifecycle helpers for wrapping an AEAD algorithm with IV generation behavior.

## Important APIs and Data Structures
`struct aead_geniv_ctx` stores the child AEAD transform. `aead_geniv_alloc()` allocates an AEAD instance for a template and `aead_init_geniv()` / `aead_exit_geniv()` initialize and tear down transform state.

## Control Flow
An AEAD template allocates a generated-IV instance, initializes its transform by allocating the child AEAD, and delegates encryption/decryption while managing IV state. Exit releases the child transform.

## Dependencies
The header depends on internal AEAD helpers and Linux type definitions.

## Integration Points
Generated-IV AEAD templates use this API to integrate with the crypto template and spawn machinery. Consumers see a normal AEAD while the template handles IV derivation/wrapping internally.

## Risks
Generated IV handling must match the mode’s security requirements; IV reuse or incorrect child context setup can compromise AEAD security. Template teardown must release the child transform exactly once.

## Test and Build Signals
Signals include AEAD template builds, generated-IV known-answer tests, allocation failure unwinding, and crypto self-tests verifying child AEAD propagation.
