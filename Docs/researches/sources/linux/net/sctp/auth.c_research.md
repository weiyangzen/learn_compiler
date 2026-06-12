# Research: sources/linux/net/sctp/auth.c

## Purpose
`auth.c` implements SCTP-AUTH support: HMAC capability metadata, endpoint and association shared-key management, association secret derivation, authenticated chunk selection, AUTH HMAC calculation, key activation/deletion/deactivation, and endpoint auth parameter allocation.

## Important APIs/Data Structures
The static `sctp_hmac_list` describes supported HMAC identifiers and digest lengths, currently SHA1 and SHA256 with reserved IDs left empty. `struct sctp_auth_bytes` holds refcounted key bytes. `struct sctp_shared_key` is a refcounted key container linked into endpoint or association key lists.

Key functions include `sctp_auth_key_put()`, `sctp_auth_shkey_create()`, `sctp_auth_shkey_release()`, `sctp_auth_destroy_keys()`, `sctp_auth_asoc_copy_shkeys()`, `sctp_auth_asoc_init_active_key()`, `sctp_auth_get_shkey()`, `sctp_auth_asoc_get_hmac()`, `sctp_auth_asoc_verify_hmac_id()`, `sctp_auth_asoc_set_default_hmac()`, `sctp_auth_send_cid()`, `sctp_auth_recv_cid()`, `sctp_auth_calculate_hmac()`, `sctp_auth_ep_add_chunkid()`, `sctp_auth_ep_set_hmacs()`, `sctp_auth_set_key()`, `sctp_auth_set_active_key()`, `sctp_auth_del_key_id()`, `sctp_auth_deact_key_id()`, `sctp_auth_init()`, and `sctp_auth_free()`.

## Control Flow
Endpoint initialization allocates default HMAC and CHUNKS parameters. Association creation copies endpoint shared keys and local auth parameters. Once peer AUTH parameters are known, `sctp_auth_asoc_init_active_key()` finds the active endpoint pair shared key, builds local and peer key vectors, orders them numerically according to SCTP-AUTH, concatenates them with the endpoint key, installs the derived association shared key, and marks already queued chunks that now require authentication.

Sending and receiving auth decisions use `sctp_auth_send_cid()` and `sctp_auth_recv_cid()` to test chunk IDs against peer or local CHUNKS parameters, ignoring forbidden chunk IDs. HMAC calculation selects the active association key or derives a temporary secret for a non-active key ID, computes SHA1 or SHA256 over the AUTH chunk and following chunks, and writes the digest in place. Key management operations add/replace keys, switch active keys, delete inactive keys, and mark keys deactivated while optionally notifying userspace.

## Dependencies
The file depends on SCTP core and auth headers, Linux crypto library helpers for SHA1/SHA256 HMAC, kernel allocation/refcount/list primitives, and SCTP ULP event notification for key-free events. It is enabled by SCTP config selecting `CRYPTO_LIB_SHA1` and `CRYPTO_LIB_SHA256`.

## Integration Points
Endpoint setup calls `sctp_auth_init()` and `sctp_auth_ep_add_chunkid()` for ASCONF when needed. Association setup calls `sctp_auth_asoc_copy_shkeys()` and later `sctp_auth_asoc_init_active_key()`. Chunk creation consults `sctp_auth_send_cid()` and may attach `chunk->shkey`. Receive processing checks `sctp_auth_recv_cid()` before accepting unauthenticated chunks. Socket options feed `sctp_auth_set_key()`, `sctp_auth_set_active_key()`, deletion, deactivation, and HMAC list configuration.

## Risks
Secret derivation must strictly match SCTP-AUTH vector ordering and parameter lengths; padding or endian mistakes would break interoperability. Key refcounts span endpoint lists, association copies, and queued chunks. Sensitive key bytes are freed with `kfree_sensitive()`, but temporary derived keys still require disciplined release. SHA1 remains mandatory for protocol compatibility but is weaker cryptographically. Replacing the active key must roll back on allocation failure to avoid losing the previous usable key.

## Test/Build Signals
Build signals include successful SCTP compilation with SHA1/SHA256 helpers. Runtime checks should cover default auth init, setting HMAC lists that require SHA1, adding authenticated chunk IDs, association key derivation with peer parameters, AUTH chunk HMAC generation/verification interoperability, active key changes, key delete/deactivate constraints, queued chunk auth marking, and cleanup with object-count debugging enabled.
