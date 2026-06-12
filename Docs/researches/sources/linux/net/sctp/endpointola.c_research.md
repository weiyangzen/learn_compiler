# Research: sources/linux/net/sctp/endpointola.c

## Purpose
`endpointola.c` implements the SCTP endpoint abstraction, representing a local SCTP socket endpoint that owns bind addresses, association lists, input processing, socket callbacks, cookie authentication key material, and endpoint-level AUTH configuration.

## Important APIs/Data Structures
The primary object is `struct sctp_endpoint`, initialized by `sctp_endpoint_init()` and allocated by `sctp_endpoint_new()`. It embeds a common base with input queue, bind address, socket/net pointers, refcount/dead state, plus endpoint lists, AUTH lists, feature flags, cookie key, and buffer policies.

Important functions include `sctp_endpoint_new()`, `sctp_endpoint_add_asoc()`, `sctp_endpoint_free()`, `sctp_endpoint_hold()`, `sctp_endpoint_put()`, `sctp_endpoint_is_match()`, `sctp_endpoint_lookup_assoc()`, `sctp_endpoint_is_peeled_off()`, and the input worker `sctp_endpoint_bh_rcv()`. Internal helpers include `gen_cookie_auth_key()` and endpoint destroy callbacks.

## Control Flow
Initialization copies SCTP namespace defaults for ASCONF, AUTH, PR-SCTP, reconf, ECN, and buffer policy. If AUTH is enabled, it allocates HMAC/CHUNKS parameters and adds ASCONF chunk IDs when needed. It initializes the common endpoint base, input queue, bind address, association list, socket callbacks, cookie HMAC key, endpoint shared-key list with null key ID 0, and takes a socket reference.

Freeing marks the endpoint dead, moves the socket state to closed, unhashes it from endpoint lookup, and drops a reference. Final destruction requires the endpoint to be dead, frees AUTH keys/parameters, input queue, bind addresses, cookie key material, SCTP port binding, then defers final socket cleanup and endpoint free through RCU.

The bottom-half receive worker pops chunks from the endpoint inqueue. It handles the AUTH plus COOKIE-ECHO special case, redoes association lookup when needed, rejects chunks that require missing AUTH, updates control/data statistics and last-heard timestamps, and dispatches each chunk to `sctp_do_sm()`.

## Dependencies
The file depends on SCTP auth, bind address, input queue, state machine, endpoint/transport lookup, socket callbacks, namespace SCTP configuration, random bytes, SHA256 HMAC key preparation, RCU, and socket reference-counting. It includes `<net/sctp/sctp.h>` and `<net/sctp/sm.h>`.

## Integration Points
Socket creation uses `sctp_endpoint_new()`. Association creation links associations through `sctp_endpoint_add_asoc()`. Packet receive paths enqueue chunks to the endpoint inqueue and schedule `sctp_endpoint_bh_rcv()`. Endpoint lookup calls `sctp_endpoint_is_match()`, while association lookup uses `sctp_endpoint_lookup_assoc()`. AUTH setup here feeds association AUTH state later.

## Risks
Endpoint lifetime spans socket references, RCU lookup, and inqueue work; processing must exit cleanly if the endpoint becomes dead or the socket endpoint pointer is cleared by state-machine side effects. Cookie key material and AUTH data are sensitive and must be zeroed/freed. The AUTH/COOKIE-ECHO special case clones skb state and must avoid leaking skipped chunks. Lookup relies on bind address and transport hash consistency.

## Test/Build Signals
Build coverage is SCTP core compilation. Runtime checks include endpoint creation/free under socket open/close, bind/unhash behavior, reference hold/put behavior, AUTH-enabled and disabled endpoint setup, ASCONF AUTH chunk list setup, association lookup from incoming chunks, peeled-off association detection, receive worker dispatch through the state machine, and cleanup verified with object-count debugging.
