# Research: sources/linux/net/rxrpc/rxgk_kdf.c

## Purpose
This file derives RxGK transport keys and usage keys from Kerberos material. It allocates/frees `rxgk_context` objects, prepares per-direction packet encryption or MIC transforms, prepares response encryption, and sets key lifetime limits.

## Important APIs and Data Structures
Important functions are `rxgk_put()`, `rxgk_generate_transport_key()`, and `rxgk_set_up_token_cipher()`. Internal helpers include `rxgk_derive_transport_key()` and `rxgk_set_up_ciphers()`. The file defines RxGK key-usage constants for client/server packet encryption, packet MICs, response encryption, and server token encryption.

## Control Flow
Context generation allocates a `struct rxgk_context`, resolves the Kerberos enctype, derives the transport key with PRF+ over epoch, cid, start time, and key number, then derives usage-specific crypto transforms. Direction selection depends on whether the connection is service or client and whether the security level is AUTH or ENCRYPT. The context records byte lifetime and expiry from token fields. Token cipher setup derives the server-token AEAD directly from a server secret and enctype.

## Dependencies
This code depends on Kerberos enctype lookup and PRF/encryption/checksum preparation helpers, RxRPC connection identity, RxGK key tokens, sensitive memory cleanup, and `rxgk_common.h` context definitions.

## Integration Points
`rxgk.c` calls `rxgk_generate_transport_key()` during initial connection setup, rekeying, response construction, and response verification. `rxgk_app.c` calls `rxgk_set_up_token_cipher()` to decrypt token containers. Packet secure/verify paths consume the AEAD/shash handles stored in contexts.

## Risks
Client/server direction constants must be paired correctly; swapping them breaks interoperability. Transport-key inputs must exactly match the protocol or peers derive different keys. Lifetime interpretation affects rekey timing and potential key overuse. Partial allocation failures must free all transforms via `rxgk_put()`.

## Test and Build Signals
Build requires `CONFIG_RXGK` and Kerberos crypto algorithms. Runtime signals include successful RxGK handshakes for multiple enctypes, MIC/encryption working in both directions, rekey after byte/time limits, token decryption with server secrets, crypto algorithm consistency checks, and no leaks of AEAD/shash objects during connection teardown.
