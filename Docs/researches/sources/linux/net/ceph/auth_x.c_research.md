# Research: sources/linux/net/ceph/auth_x.c

## Purpose
Implements the CephX authentication backend, including ticket acquisition, renewal, service authorizers, challenge/reply verification, connection-secret decoding, and message signing/checking.

## Important APIs and Data Structures
`struct ceph_x_info` stores the client secret, server challenge, wanted/have key mask, RB-tree of `struct ceph_x_ticket_handler`, and reusable AUTH authorizer. `struct ceph_x_authorizer` stores service ticket data, cloned session key, nonce, encrypted buffer, and secret id. The public entry is `ceph_x_init()`, which installs `ceph_x_ops`.

## Control Flow
Startup receives a monitor challenge, builds `CEPHX_GET_AUTH_SESSION_KEY`, decodes AUTH and optional service tickets, and loops with `-EAGAIN` until all wanted keys exist. Later requests use the AUTH ticket to request principal service keys. Service authorization builds `authorize_a` with ticket blob and encrypted `authorize_b` with nonce; challenge replies re-encrypt with server challenge plus one; final replies must decrypt and return nonce plus one.

## Dependencies
Depends on Ceph crypto wrappers, ticket wire structures, decode/encode helpers, random bytes, RB-trees, messenger feature flags, and Ceph entity strings.

## Integration Points
Called by the generic auth dispatcher for CephX protocol. Messenger service handshakes use its authorizers and message-signature callbacks. It consumes crypto keys parsed by `ceph_common.c` and prepared by `crypto.c`.

## Risks
Ticket lifetime logic must clear expired `have_keys` and request renewals. Encryption offsets differ for AES and AES256KRB5. Nonce, challenge, secret-id, and key-usage mistakes can silently break authentication. Sensitive connection secrets are explicitly zeroed after decode and must remain so.

## Test/Build Signals
Exercise AES and AES256KRB5 keys, initial challenge, AUTH ticket renewal, service ticket fetch, authorizer challenge/reply, bad nonce, expired tickets, invalidated authorizers, and signed-message mismatch paths.
