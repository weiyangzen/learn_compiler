# Research: sources/linux/net/rxrpc/rxgk.c

## Purpose
This file implements the YFS RxGK GSSAPI/Kerberos-based RxRPC security class. It handles server-key parsing, connection key setup and rekeying, packet integrity/encryption, challenge and response construction, userspace/kernel challenge response hooks, response authenticator verification, and registration as `rxgk_yfs`.

## Important APIs and Data Structures
The exported security object is `const struct rxrpc_security rxgk_yfs`. Important internal APIs include `rxgk_preparse_server_key()`, `rxgk_init_connection_security()`, `rxgk_get_key()`, `rxgk_rekey()`, `rxgk_alloc_txbuf()`, `rxgk_secure_packet()`, `rxgk_verify_packet()`, `rxgk_issue_challenge()`, `rxgk_validate_challenge()`, `rxgk_kernel_query_challenge()`, `rxgk_kernel_respond_to_challenge()`, `rxgk_sendmsg_respond_to_challenge()`, `rxgk_construct_response()`, and `rxgk_verify_response()`. It uses `struct rxgk_context` from `rxgk_common.h` and RxGK key tokens from the rxrpc key type.

## Control Flow
Client/security setup derives an initial transport-key context. Packet transmit obtains the current context, validates the key, writes the low key number into the RxRPC checksum field, then either sends plaintext, adds a MIC, or encrypts an `rxgk_header` plus data. Receive obtains the key named by the packet checksum field, rekeys if needed, and verifies MIC or decrypts/authenticates encrypted packets. Server challenge sends a random nonce; client response packages start time, ticket, and encrypted authenticator. Server response verification decrypts the token, instantiates a session key, derives transport keys, decrypts the authenticator, validates nonce/level/epoch/cid/call counters, and installs the key.

## Dependencies
This file depends on Kerberos crypto helpers, RxGK KDF helpers, RxGK app token decoding, skbs, keyrings, RxRPC connection/call/channel state, OOB challenge plumbing, UDP output, and XDR padding helpers.

## Integration Points
`security.c` selects `rxgk_yfs` for `RXRPC_SECURITY_YFS_RXGK`. `oob.c` and `recvmsg.c` expose challenges to applications. `output.c` posts generated RESPONSE skbs. `rxgk_app.c` decodes default YFS tickets, and `rxgk_kdf.c` derives transport/usage keys.

## Risks
Only low 16 bits of key number are carried on wire, so rekey window logic must avoid accepting stale/future keys. Context refcounts and ring replacement must be balanced. Authenticator parsing directly updates channel call counters and must reject regressions or active-call jumps. Crypto length/padding errors map to protocol aborts except temporary allocation failures.

## Test and Build Signals
Build requires `CONFIG_RXGK` and Kerberos crypto support. Runtime signals include RxGK challenge cmsgs, kernel/userspace response success, encrypted and MIC-protected DATA exchange, rekey on byte/time exhaustion, BADKEYNO aborts for stale keys, server key descriptions, and rxperf operation with YFS RxGK keys.
