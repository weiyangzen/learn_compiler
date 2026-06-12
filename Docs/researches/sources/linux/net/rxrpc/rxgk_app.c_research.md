# Research: sources/linux/net/rxrpc/rxgk_app.c

## Purpose
This file implements application-specific RxGK token handling for the default YFS form. It decrypts server tokens, decodes YFS tickets, and converts them into normal `rxrpc` client keys that the rest of RxRPC security code can use.

## Important APIs and Data Structures
The main functions are `rxgk_yfs_decode_ticket()` and `rxgk_extract_token()`. They process RxGK/XDR structures such as `rxgk_key`, `RXGK_AuthName`, `RXGK_Token`, and `RXGK_TokenContainer`, then instantiate `key_type_rxrpc` keys containing `RXRPC_SECURITY_YFS_RXGK` tokens. They use `struct krb5_buffer`, `struct rxrpc_key_token`, server rxrpc_s keys, and Kerberos AEAD token ciphers.

## Control Flow
`rxgk_extract_token()` parses the token container to get kvno, enctype, and encrypted token length; looks up the matching server key; derives a token decryptor; decrypts the ticket blob; then delegates to the security class default ticket decoder. `rxgk_yfs_decode_ticket()` validates ticket length, builds an XDR-form rxrpc key payload by copying ticket fields and key material into the expected layout, allocates an unquotaed key, instantiates it, marks the token as non-leaking, and returns the key to response verification.

## Dependencies
This file depends on RxRPC key type internals, Linux key management, Kerberos crypto helpers from `rxgk_common.h`, server-key lookup from `security.c`, skb abort reporting, XDR alignment helpers, and current credentials for temporary key ownership.

## Integration Points
`rxgk.c` calls `rxgk_extract_token()` while verifying a server-side RESPONSE. The resulting key supplies the K0 material used by `rxgk_kdf.c` to derive transport keys. Server keys are searched from the service socket keyring.

## Risks
The code constructs a key payload manually; layout drift with the rxrpc key parser would break decoding. The TODO comments note current credentials/socket owner handling is not final. Ticket length and XDR rounding checks are critical to avoid overreads. Server-key lookup errors are translated into different abort causes, so error mapping affects interoperability and diagnostics.

## Test and Build Signals
Build requires `CONFIG_RXGK`, `key_type_rxrpc`, and Kerberos crypto. Runtime signals include successful RESPONSE token decryption, key instantiation with a YFS RxGK token, correct handling of missing/expired/rejected server keys, short-token aborts, and rxperf/server handshakes using configured YFS RxGK server keys.
