# Research: sources/linux/net/ceph/auth_none.c

## Purpose
Implements the no-authentication Ceph auth backend. It carries minimal state, accepts monitor replies, and builds simple service authorizers that identify the client entity and global id.

## Important APIs and Data Structures
The backend state is `struct ceph_auth_none_info` with a `starting` flag. Service authorizers are `struct ceph_none_authorizer`, containing a base authorizer and fixed 128-byte encoded buffer. The public initializer is `ceph_auth_none_init()`.

## Control Flow
Initialization allocates private state, sets protocol `CEPH_AUTH_NONE`, and installs `ceph_auth_none_ops`. `build_request()` emits no payload. `handle_reply()` marks authentication complete and records the monitor-provided global id. `create_authorizer()` allocates an authorizer, encodes version, entity name, and global id, and exposes the encoded buffer to the handshake.

## Dependencies
Uses generic auth structures and encode helpers from Ceph headers. It relies on `ceph_auth_entity_name_encode()` and `ceph_auth_set_global_id()` from `auth.c`.

## Integration Points
Selected by `auth.c` when the monitor chooses `CEPH_AUTH_NONE` or msgr2 has no configured key. Service connections consume the generated authorizer buffer but receive no reply buffer or signature callbacks.

## Risks
The fixed 128-byte authorizer buffer assumes entity-name encoding remains small enough; unusually long names can return `-ERANGE`. This mode provides identity only, not cryptographic authentication or message signing.

## Test/Build Signals
Builds with `auth_none.o` in libceph. Exercise no-secret mount/session setup, global-id propagation, repeated resets, service authorizer creation, and overlong client names.
