# Research: sources/linux/net/rxrpc/rxkad.c

## Purpose
This file implements the legacy Kerberos/rxkad RxRPC security class. It handles rxkad server-key parsing, client connection cipher setup, packet checksum/auth/encryption, challenge/response creation, server-side ticket/response verification, and registration as `rxkad`.

## Important APIs and Data Structures
The exported security object is `const struct rxrpc_security rxkad`. Important functions include `rxkad_preparse_server_key()`, `rxkad_init_connection_security()`, `rxkad_alloc_txbuf()`, `rxkad_secure_packet()`, `rxkad_verify_packet()`, `rxkad_issue_challenge()`, `rxkad_validate_challenge()`, `rxkad_respond_to_challenge()`, `rxkad_kernel_respond_to_challenge()`, `rxkad_verify_response()`, and `rxkad_clear()`. Packet/security structures include `rxkad_level1_hdr`, `rxkad_level2_hdr`, `struct rxkad_challenge`, `struct rxkad_response`, and `struct rxrpc_crypt`.

## Control Flow
Server keys must be 8-byte DES material and preallocate a PCBC DES cipher. Client setup creates an fcrypt cipher from the token session key, validates the requested security level, and primes a checksum IV. Packet transmit computes a nonzero header checksum and then sends plaintext, encrypts a small auth header, or encrypts the full payload depending on security level. Receive recomputes the checksum and decrypts/verifies level-specific packet headers. Server challenge sends a nonce; client response embeds connection/channel state and ticket, encrypts response fields, and posts a RESPONSE skb. Server verification decrypts the ticket, validates lifetime and printable principal fields, decrypts response fields, checks nonce/call counters/security level, and creates a server data key.

## Dependencies
This code depends on Linux crypto skcipher APIs, rxrpc key token formats, server key lookup, RxRPC connection/channel state, skb scatter-gather helpers, output response posting, abort helpers, and protocol structures from `protocol.h`.

## Integration Points
`security.c` selects rxkad when key tokens or incoming packets use `RXRPC_SECURITY_RXKAD`. `recvmsg.c` and `oob.c` expose challenge response hooks, though rxkad userspace sendmsg response is intentionally unsupported. `output.c` sends generated RESPONSE packets.

## Risks
DES/fcrypt/pcbc behavior is legacy and strict about 8-byte alignment. Ticket parsing is hand-written and must reject malformed strings, timestamps, lengths, and unsupported ticket types. Call counter validation protects channel reuse. Shared global response-decrypt cipher state is mutex-protected and must remain serialized.

## Test and Build Signals
Build requires `CONFIG_RXKAD` and required crypto algorithms. Runtime signals include rxkad server key creation, encrypted/auth/plain DATA exchange, challenge/response success, rejection of expired/future tickets, checksum aborts on corruption, `rxkad_kernel_respond_to_challenge()` success, and rxperf operation using the built-in rxkad test key.
