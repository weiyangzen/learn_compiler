# Research: sources/linux/net/rxrpc/security.c

## Purpose
This file dispatches RxRPC security-class operations. It registers available security modules, selects client and incoming security handlers, initializes connection security, and looks up server keys for rxkad/rxgk handshakes.

## Important APIs and Data Structures
The central table is `rxrpc_security_types[]`, containing no-security plus optional `rxkad` and `rxgk_yfs`. Important APIs are `rxrpc_init_security()`, `rxrpc_exit_security()`, `rxrpc_security_lookup()`, `rxrpc_init_client_call_security()`, `rxrpc_init_client_conn_security()`, `rxrpc_get_incoming_security()`, and `rxrpc_look_up_server_security()`. It operates on `struct rxrpc_security`, `struct rxrpc_key_token`, `struct rxrpc_call`, `struct rxrpc_connection`, server socket keyrings, and `rxrpc_s` keys.

## Control Flow
Module initialization calls each configured security class `init()` and unwinds on failure. Client call setup validates the supplied key, scans its tokens, selects the first supported security class, and stores the security index on the call. Client connection setup finds the matching token and invokes the class connection initializer while holding `security_lock`, transitioning from unsecured to client-secured on success. Incoming packets resolve their security index and abort early if unsupported or if a protected service lacks keys. Server-key lookup builds a key description from service id, security index, optional kvno, and optional enctype, then searches the service socket keyring and validates the result.

## Dependencies
This file depends on optional `CONFIG_RXKAD` and `CONFIG_RXGK`, Linux key management, rxrpc key types, connection/socket locking, abort helpers, and security module method tables.

## Integration Points
Call creation, connection setup, incoming service connection handling, rxkad ticket verification, and rxgk token extraction all route through this file. It binds socket keyring configuration to security-module handshakes.

## Risks
Token selection uses the first supported token for client calls, so key payload ordering matters. Incoming protected calls without service keys are rejected before deeper parsing. Server key description formats must match key creation sites such as rxperf and user configuration. Init unwind must call `exit()` only for already initialized classes.

## Test and Build Signals
Signals include successful module init/exit with configured security classes, client calls selecting no-security/rxkad/rxgk as expected, connection transition out of unsecured state, incoming unsupported-security aborts, no-service-key aborts, server keyring lookup by service/security/kvno/enctype, and successful rxkad/rxgk handshakes.
