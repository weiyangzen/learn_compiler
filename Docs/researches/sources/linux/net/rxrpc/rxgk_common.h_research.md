# Research: sources/linux/net/rxrpc/rxgk_common.h

## Purpose
This header defines shared RxGK security context state, XDR alignment helpers, cross-file function declarations, and inline wrappers that translate Kerberos crypto errors into RxGK abort/error codes.

## Important APIs and Data Structures
The central type is `struct rxgk_context`, which refcounts a per-key-number context and stores key number, flags, expiry, byte lifetime, enctype, source key pointer, transmit/receive AEAD or checksum transforms, and response encryption transform. Helper macros include `xdr_round_up()`, `xdr_round_down()`, and `xdr_object_len()`. Declared functions span `rxgk_app.c` and `rxgk_kdf.c`. Inline helpers are `rxgk_decrypt()` and `rxgk_verify_mic()`.

## Control Flow
The inline decrypt/MIC helpers set up a single-entry scatterlist over a flat buffer, call Kerberos crypto routines, adjust the data pointer and length on success, and map checksum, protocol, message-size, and unsupported-enctype errors to RxGK protocol codes for callers to abort with. There is no independent state-machine control flow in the header.

## Dependencies
The header depends on Kerberos crypto interfaces, AEAD, skcipher, shash, RxRPC connection/key declarations from including files, and RxGK abort constants. It assumes callers pass mutable data pointers and lengths for decrypted/verified content.

## Integration Points
`rxgk.c` uses `struct rxgk_context` for packet protection, challenge responses, response verification, and rekeying. `rxgk_kdf.c` allocates and fills contexts. `rxgk_app.c` uses the shared decrypt helper for token extraction. Error-code mappings feed `rxrpc_abort_conn()` and `rxrpc_abort_eproto()` decisions.

## Risks
The helper functions mutate caller pointers and lengths; callers must preserve original base addresses if needed. Decrypted offsets must be XDR/word aligned where required. Error mapping is protocol-visible and must stay consistent with RxGK expectations. Context references must be released with `rxgk_put()`.

## Test and Build Signals
Build coverage requires `CONFIG_RXGK` and Kerberos crypto headers. Runtime signals include successful MIC verification, encrypted-token/authenticator decryption, expected abort codes on corrupt ciphertext or short packets, refcount cleanup of `rxgk_context`, and correct behavior across supported Kerberos enctypes.
