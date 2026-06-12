# Research: sources/linux/net/rxrpc/key.c

## Purpose

`key.c` implements the `rxrpc` Linux key type for client and generated security credentials. It parses legacy v1 and AFS/YFS XDR token payloads, stores token lists, describes and reads keys, requests socket keys by description, creates server data keys, and creates null anonymous keys.

## Important APIs and Data Structures

- `key_type_rxrpc` defines the key type callbacks: preparse, free_preparse, instantiate, destroy, describe, and read.
- `rxrpc_request_key()` requests and attaches a named rxrpc key to a socket.
- `rxrpc_get_server_data_key()` creates an internal rxrpc key from server-side session key data.
- Exported `rxrpc_get_null_key()` creates a zero-payload key for anonymous/no-security use.
- `rxrpc_preparse()` parses no-security, v1 rxkad payloads, or delegates XDR payloads to `rxrpc_preparse_xdr()`.
- `rxrpc_preparse_xdr_rxkad()` parses RxKAD AFS token wrappers.
- `rxrpc_preparse_xdr_yfs_rxgk()` parses YFS-RxGK token wrappers.
- `rxrpc_read()` returns AFS-style keys in XDR form.
- Token data uses `struct rxrpc_key_token` with rxkad or rxgk payloads from `<keys/rxrpc-type.h>`.

## Control Flow

Key instantiation calls `rxrpc_preparse()`. Empty payloads instantiate a no-security key. Larger aligned payloads are first tried as XDR: `rxrpc_preparse_xdr()` validates flags, printable cell name, token count, token lengths, and full consumption, then parses supported token security indexes. RxKAD tokens allocate a token plus `kad` payload, copy vice ID, kvno, session key, ticket, and expiry. YFS-RxGK tokens validate six 64-bit fields, level, enctype, bounded key and ticket lengths, expiry, allocate padded ticket storage, and append the token.

If XDR parsing does not apply, `rxrpc_preparse()` expects v1 payload format, validates version, security index, size, and ticket length, then creates one RxKAD token. Successful parsing appends tokens to `prep->payload.data[0]`, increments token count in `payload.data[1]`, updates quota length, and reduces key expiry when token expiry is sooner.

Destroy/free paths walk token lists and free security-specific payloads. `rxrpc_describe()` prints key description and token type labels. `rxrpc_request_key()` copies a socket option string, requests a net-domain key, and stores it on the socket. `rxrpc_get_server_data_key()` builds a v1 rxkad key with no ticket and attaches it to a connection. `rxrpc_read()` computes an AFS XDR output size and encodes supported tokens unless `no_leak_key` suppresses key/ticket leakage.

## Dependencies

The file depends on the Linux key retention service, net-domain keys, credential APIs, XDR endian helpers, key quota accounting, socket pointer copying, crypto type definitions for rxkad/rxgk payloads, and rxrpc time conversion helpers from public rxrpc key headers. It integrates with security modules that consume parsed tokens.

## Integration Points

Socket setup uses `rxrpc_request_key()` to attach client credentials. Security initialization reads `key->payload.data[0]` tokens. Server-side security response verification can call `rxrpc_get_server_data_key()` to install a session key on a connection. Other kernel code can call `rxrpc_get_null_key()` for anonymous domains. AF_RXRPC module init registers `key_type_rxrpc`.

## Risks

This file parses untrusted key payload blobs, so length, padding, alignment, expiry, and integer overflow checks are critical. `prep->data` and `prep->datalen` are advanced during legacy parsing; error paths must leave allocated token memory owned by preparse cleanup or freed locally. XDR readback must avoid leaking secrets when `no_leak_key` is set. Unsupported token types should not make the whole key unusable if another supported token succeeds, except for hard parse errors. Generated server keys currently ignore the supplied `kvno` and store `kvno = 0`, which is a behavior to be aware of.

## Test and Build Signals

Signals include registering/unregistering `key_type_rxrpc`, instantiating empty null keys, parsing valid v1 RxKAD keys, rejecting malformed sizes and oversized tickets, parsing valid AFS RxKAD and YFS-RxGK XDR tokens, correct key expiry, `request_key_net()` lookup by socket option, successful server data key creation, correct key description strings, correct `read()` size reporting and XDR encoding, and no KASAN leaks on parse failures.
