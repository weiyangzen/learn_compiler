# Research: sources/linux/net/sunrpc/auth_unix.c

## Purpose
This file implements SunRPC client AUTH_UNIX authentication. It marshals local process credentials into the traditional UNIX auth wire format and validates server reply verifiers, without supporting AUTH_SHORT credential caching.

## Important APIs/Data Structures
- `authunix_ops` registers the `RPC_AUTH_UNIX` flavor.
- `unix_auth` is the singleton auth handle for AUTH_UNIX.
- `unix_credops` defines credential matching, marshaling, refresh, validation, and generic body wrap/unwrap.
- `unix_pool` is a mempool for `struct rpc_cred` allocation when asynchronous credential lookup cannot sleep or regular allocation fails.
- `unx_lookup_cred()` creates per-caller `struct rpc_cred` instances initialized from `struct auth_cred`.

## Control Flow
- `rpc_init_authunix()` creates the credential mempool during SunRPC initialization, and `rpc_destroy_authunix()` destroys it.
- `unx_lookup_cred()` first tries normal allocation, then falls back to the mempool for async lookup, initializes the credential, and marks it up to date.
- `unx_match()` compares fsuid, fsgid, and up to `UNX_NGROUPS` supplementary groups to decide whether a cached credential can be reused.
- `unx_marshal()` encodes flavor, credential length, stamp, client nodename, uid, gid, group array, and a NULL verifier.
- `unx_validate()` accepts NULL, UNIX, or SHORT reply verifiers, skips the verifier body, and updates auth reply slack/alignment sizes.

## Dependencies
- Uses kernel credential and user namespace APIs to map `kuid_t` and `kgid_t` into wire uid/gid values.
- Depends on SunRPC auth helpers, XDR stream helpers, and generic credential lifetime routines.
- Uses RCU to defer credential freeing and `put_cred()` until after readers are done.

## Integration Points
- Used by NFS and other RPC clients that require AUTH_UNIX.
- Called by the client FSM in `clnt.c` during credential refresh, request header marshaling, and reply verifier validation.
- Client nodename and optional client credential user namespace come from `struct rpc_clnt`.

## Risks
- Only the first `UNX_NGROUPS` supplementary groups are marshaled, so access behavior can differ from local credentials with larger group sets.
- `unx_marshal()` reserves space after writing group words in a way tied to XDR stream internals; buffer sizing via `UNX_CALLSLACK` must remain correct.
- Reply verifier size directly updates auth slack fields, so malformed but bounded verifier sizes can influence later receive alignment.
- Singleton auth lifetime and per-credential RCU freeing need to remain compatible with generic auth cache changes.

## Test/Build Signals
- Build coverage requires the SunRPC client auth framework and mempool support.
- Runtime tests should check AUTH_UNIX calls for different uid/gid/group sets, long nodenames, and user namespace mappings.
- Negative tests should cover oversized reply verifier lengths, unsupported verifier flavors, and allocation fallback behavior.
