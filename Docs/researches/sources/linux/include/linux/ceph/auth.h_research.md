# Research: sources/linux/include/linux/ceph/auth.h

## Purpose
Declares the Ceph authentication client abstraction used to negotiate monitor authentication, create service authorizers, and sign or verify Ceph messages.

## Important APIs/Data Structures
`struct ceph_authorizer` has a destroy callback. `struct ceph_auth_handshake` stores authorizer buffers, reply buffers, and message signing callbacks. `struct ceph_auth_client_ops` defines protocol-specific authentication, request/reply, authorizer, reset, destroy, and signature operations. `struct ceph_auth_client` stores protocol, private state, ops, entity name, global ID, key, wanted services, connection modes, and mutex.

## Control Flow
Clients initialize auth, build hello/auth requests, handle monitor replies, negotiate more/done states, create or update service authorizers, handle challenges, verify replies, sign/check messages, invalidate authorizers, reset, and destroy.

## Dependencies
Includes Ceph types and Ceph buffer headers; forward declares `ceph_msg`.

## Integration Points
Used by Ceph monitor connections, MDS/OSD service connection setup, messenger authentication handshakes, and message signature verification.

## Risks
Session keys and connection secrets are passed through caller-provided buffers and lengths. Bad-method handling must correctly negotiate protocol and mode fallbacks without accepting unsupported authentication.

## Test/Build Signals
Tests should cover auth negotiation, EAGAIN multi-step replies, authorizer challenge/reply flows, bad-method fallback, global ID assignment, and message signing/checking.
