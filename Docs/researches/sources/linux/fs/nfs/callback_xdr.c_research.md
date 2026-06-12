# Research: sources/linux/fs/nfs/callback_xdr.c

## Purpose
`callback_xdr.c` implements NFSv4 callback RPC wire handling. It decodes CB_COMPOUND requests, preprocesses operations by minor version and session rules, dispatches callback procedures, encodes operation and compound replies, and registers callback RPC service versions.

## Important APIs/Data Structures
- `struct callback_op` maps each callback opcode to decode, process, encode, and response-size metadata.
- Decode helpers parse strings, filehandles, bitmaps, stateids, layout recalls, device notifications, CB_SEQUENCE referring calls, recall-any masks, recall-slot targets, lock owners, and optional offload responses.
- Encode helpers produce compound headers, operation headers, GETATTR attributes, and CB_SEQUENCE results.
- `process_op()` is the per-operation decode/dispatch/encode path.
- `nfs4_callback_compound()` is the CB_COMPOUND procedure for request-level decode, client authentication, operation loop, slot cleanup, and reply status.
- `nfs4_callback_version1` and `nfs4_callback_version4` export SUNRPC service versions used by `callback.c`.

## Control Flow
1. `nfs4_callback_compound()` decodes the compound header, finds and authenticates the v4.0 client by callback identifier when needed, writes a reply header placeholder, then loops over requested operations.
2. `process_op()` decodes the opcode, selects the valid operation table entry for minor version 0, 1, or 2, decodes arguments when response space is available, calls the semantic handler, writes the operation header, and encodes operation-specific results.
3. Minor version 1+ preprocessing requires `OP_CB_SEQUENCE` as the first operation and rejects subsequent operations before a valid sequence.
4. `nfs4_callback_sequence()` may set `cps->drc_status`; later operations in the compound return that status without running.
5. After the loop, the compound status and operation count are filled, any backchannel slot is freed, and the client reference is dropped.
6. Service procedure tables expose CB_NULL and CB_COMPOUND for callback program versions 1 and 4.

## Dependencies
- SUNRPC svc and XDR stream APIs.
- Callback operation handlers declared in `callback.h` and implemented in `callback_proc.c`.
- NFSv4 client lookup/auth helpers such as `nfs4_find_client_ident()`, `check_gss_callback_principal()`, and `nfs_put_client()`.
- NFSv4 session slot helpers for freeing callback slots after compound processing.
- Protocol constants from `<linux/nfs4.h>` and internal NFS headers.

## Integration Points
- Registered through `nfs4_callback_program` in `callback.c`.
- Uses `callback.h` structs as the decoded/encoded ABI between wire logic and procedure handlers.
- Ties v4.0 callback identity to callback identifier and v4.1+ callback identity to CB_SEQUENCE.
- Sets backchannel timeout fields on the request from the matched client's RPC timeout settings.

## Risks
- Decode routines allocate nested referring-call and device-notification arrays; error paths must free partially decoded arrays exactly once.
- `process_op()` uses a generic `rq_argp` and `rq_resp` scratch area sized in the service procedure table; adding larger callbacks requires matching size updates.
- Minor-version preprocessing enforces protocol ordering. A mistake can allow non-session operations to run without `cps->clp` or reject legal callbacks.
- GETATTR encoding reserves an attribute-length field and backfills it; any encode failure after partial data must return a resource status cleanly.
- The code uses internal `NFS4ERR_RESOURCE_HDR` to distinguish header encode/decode overflow from normal operation resource errors.

## Test/Build Signals
- Build with NFSv4 callback support and with/without `CONFIG_NFS_V4_2`.
- XDR tests should include malformed filehandles, long tags, illegal minor versions, bad callback opcodes, CB_SEQUENCE position violations, device notify allocation/error paths, and successful GETATTR/SEQUENCE response encoding.
- Service registration should expose callback versions 1 and 4 with CB_NULL and CB_COMPOUND procedures.
