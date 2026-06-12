# Research: sources/linux/include/net/sctp/auth.h

## Purpose
This header declares SCTP-AUTH data structures and APIs for HMAC algorithm negotiation, shared key management, authenticated chunk configuration, and HMAC calculation.

## Important APIs/data structures
- `struct sctp_hmac` describes an SCTP HMAC identifier and digest length.
- `struct sctp_auth_bytes` stores refcounted key bytes.
- `struct sctp_shared_key` links a key id to key material and deactivation state.
- Key helpers include `sctp_auth_key_hold()`, `sctp_auth_key_put()`, `sctp_auth_shkey_create()`, `sctp_auth_shkey_hold()`, and `sctp_auth_shkey_release()`.
- Association/endpoint APIs include active-key initialization, shared-key lookup/copy, default HMAC selection, HMAC id verification, send/receive chunk-auth checks, and `sctp_auth_calculate_hmac()`.

## Control flow
Endpoint-level AUTH state is initialized with `sctp_auth_init()`, configured through HMAC/chunk/key setters, copied to associations, and used to select active keys and algorithms. Outbound and inbound chunks query `sctp_auth_send_cid()` or `sctp_auth_recv_cid()` to decide whether authentication applies, then HMAC calculation uses association state and the selected endpoint key.

## Dependencies
The file depends on list and refcount support and forward declarations from SCTP core structures and UAPI AUTH parameter types.

## Integration points
It integrates with `struct sctp_endpoint` and `struct sctp_association` fields declared in `structs.h`, SCTP chunk building in `sm.h`, and SCTP constants for HMAC ids and authenticated chunk limits.

## Risks
Key refcounting and deactivation semantics must be exact to avoid use-after-free or accepting stale keys. Negotiated HMAC and chunk lists must reject forbidden or unsupported values. HMAC calculation must use stable skb/chunk contents and correct allocation context.

## Test/build signals
Build coverage depends on SCTP AUTH code paths. Runtime signals include setting AUTH keys, activating/deactivating keys, negotiated HMAC behavior, authenticated DATA/control chunks, and rejection of bad HMAC ids or key ids.
