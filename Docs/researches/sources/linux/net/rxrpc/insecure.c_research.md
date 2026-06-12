# Research: sources/linux/net/rxrpc/insecure.c

## Purpose

`insecure.c` implements the built-in "none" rxrpc security class. It provides no encryption or authentication, but supplies the required `struct rxrpc_security` callbacks so unsecured connections can allocate DATA buffers, send packets, verify received packets as acceptable, and reject inappropriate challenge/response traffic.

## Important APIs and Data Structures

- `rxrpc_no_security` is the exported security module descriptor for `RXRPC_SECURITY_NONE`.
- `none_init_connection_security()` succeeds without installing crypto state.
- `none_alloc_txbuf()` allocates a DATA txbuf sized up to `RXRPC_JUMBO_DATALEN`.
- `none_secure_packet()` sets packet length and marks full-size packets jumboable.
- `none_verify_packet()` accepts received packets without verification.
- `none_validate_challenge()` aborts if a no-security connection receives a CHALLENGE.
- `none_sendmsg_respond_to_challenge()` rejects userspace challenge response attempts with `-EINVAL`.
- `none_verify_response()` aborts if a no-security connection receives a RESPONSE.
- `none_free_call_crypto()`, `none_clear()`, `none_init()`, and `none_exit()` are no-op lifecycle callbacks.

## Control Flow

When a connection or call uses security index 0, the security lookup code selects `rxrpc_no_security`. Client connection allocation may transition directly to `RXRPC_CONN_CLIENT` when this module is selected. During send, output allocates txbufs through `none_alloc_txbuf()` and finalizes them through `none_secure_packet()` without adding security headers. During receive, `none_verify_packet()` returns success. If challenge or response packets appear on a no-security connection, the module treats them as protocol errors and aborts the connection.

## Dependencies

The file depends on `net/af_rxrpc.h`, internal txbuf allocation, protocol constants, and `rxrpc_abort_conn()` for invalid challenge/response handling. It uses no crypto APIs despite implementing the security interface.

## Integration Points

`ar-internal.h` declares `rxrpc_no_security`; `security.c` includes it in the security class table and defaults incoming security to it where appropriate. `conn_object.c` initializes new connections with it. `conn_client.c` uses it to skip client security handshake. Output, input, and connection event paths call through the common `struct rxrpc_security` interface.

## Risks

The module intentionally provides no protection, so it must only be selected when anonymous/no-security traffic is acceptable. It still must reject CHALLENGE/RESPONSE packets to avoid invalid state transitions on unsecured connections. `none_secure_packet()` marks full-size packets jumboable, so mistakes in sizing could interact with jumbo output. Because callbacks are no-ops, teardown code must tolerate absent per-call and per-connection crypto state.

## Test and Build Signals

Signals include successful unsecured client and service calls, direct client state transition without challenge, DATA packet transmission with no security overhead, accepted DATA/ACK verification, connection aborts on unexpected CHALLENGE or RESPONSE, and clean teardown with no crypto resources. Build should succeed without `CONFIG_RXKAD`.
