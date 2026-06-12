# Research: sources/linux/fs/afs/cm_security.c

## Purpose
Handles cache-manager RxRPC security challenge responses and, when RxGK is enabled, creates callback security keys and YFS callback appdata tokens.

## Important APIs/data structures
- `afs_process_oob_queue()` dequeues RxRPC out-of-band challenge packets.
- `afs_respond_to_challenge()` validates service/security class and dispatches to rxkad/rxgk responders.
- `afs_create_token_key()` creates a `rxrpc_s` key for YFS cache-manager callback security under `CONFIG_RXGK`.
- `afs_create_yfs_cm_token()` builds encrypted YFS appdata containing UUIDs, capabilities, callback key, and token container.
- `AFS_CAP_ERROR_TRANSLATION` is advertised in appdata/capabilities.

## Control flow
OOB work repeatedly dequeues challenge packets and responds to `RXRPC_OOB_CHALLENGE`. Challenge response rejects unknown services/security classes, delegates RXKAD/RXGK to kernel helpers, and for YFS RxGK file-service challenges lazily builds per-server callback appdata under `cm_token_lock`. Token-key creation allocates a keyring, attaches it to the RxRPC socket, finds AES128 Kerberos enctype support, creates random key material, and stores the key. YFS token creation sizes nested XDR objects, fills appdata/token fields, encrypts the token payload, and stores it on the server.

## Dependencies
Depends on RxRPC kernel challenge APIs, optional `CONFIG_RXKAD`/`CONFIG_RXGK`, kernel keyrings, Kerberos crypto helpers, random bytes, AFS/YFS service IDs, server UUID/token locks, and socket security keyring APIs.

## Integration points
The AFS network socket schedules `afs_process_oob_queue()`. Server address peer appdata from `addr_list.c` allows challenges to recover `afs_server` for YFS callback tokens. `cmservice.c` exposes the callback service these tokens protect.

## Risks
Security code is configuration-sensitive: unsupported classes must reject cleanly, and missing token keys produce `-ENOKEY`. XDR size arithmetic and encryption offsets must match protocol layouts exactly. Appdata is cached per server and protected by a mutex; lifetime must match server teardown.

## Test/build signals
Build matrices should include no RXGK, RXKAD, and RXGK. Runtime tests should inject challenges for accepted/rejected services, verify keyring creation, validate YFS appdata lengths/encryption success, and ensure OOB packets are freed.
