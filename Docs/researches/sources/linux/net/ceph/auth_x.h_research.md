# Research: sources/linux/net/ceph/auth_x.h

## Purpose
Declares CephX backend-private state structures used by `auth_x.c`.

## Important APIs and Data Structures
`struct ceph_x_ticket_handler` maps one service id to a session key, ticket blob, secret id, renewal time, and expiry time, and is stored in an RB-tree. `struct ceph_x_authorizer` embeds a generic authorizer plus service session key, ticket buffer, nonce, secret id, and aligned encryption scratch buffer. `struct ceph_x_info` holds the client secret, start/challenge state, key bitmask, ticket handler tree, and AUTH authorizer.

## Control Flow
The header has no runtime flow, but its layouts drive ticket caching, authorizer construction, and cleanup in `auth_x.c`.

## Dependencies
Includes RB-tree support, generic Ceph auth definitions, local crypto key definitions, and CephX protocol wire declarations.

## Integration Points
Included only by the CephX implementation and generic auth initialization path. `CEPHX_AU_ENC_BUF_LEN` constrains encrypted challenge/signature scratch operations.

## Risks
Structure-size or alignment changes can affect encrypted buffer assumptions. Ticket handler lifetime must match RB-tree cleanup and `ceph_buffer` reference rules. The fixed 128-byte authorizer encryption buffer must remain large enough for supported signature and challenge payloads.

## Test/Build Signals
Compilation with `auth_x.c` is the build signal. Functional coverage comes from CephX ticket acquisition, authorizer construction, challenge handling, and message signing tests.
