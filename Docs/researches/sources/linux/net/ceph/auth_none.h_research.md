# Research: sources/linux/net/ceph/auth_none.h

## Purpose
Declares the no-authentication backend-private structures and initializer used by the generic Ceph auth layer.

## Important APIs and Data Structures
`struct ceph_none_authorizer` embeds `struct ceph_authorizer`, a 128-byte encoded authorizer buffer, and its length. `struct ceph_auth_none_info` holds the backend `starting` state. `ceph_auth_none_init()` installs the backend into a `struct ceph_auth_client`.

## Control Flow
The header has no executable flow. It defines the layout consumed by `auth_none.c` when allocating backend state and service authorizers.

## Dependencies
Includes Linux slab support and `linux/ceph/auth.h` for generic auth types. Protected by `_FS_CEPH_AUTH_NONE_H`.

## Integration Points
Included by `auth.c` for backend initialization and by `auth_none.c` for structure definitions. The structures are private to the libceph auth implementation rather than public UAPI.

## Risks
Changing `ceph_none_authorizer.buf` size requires checking entity-name/global-id encoding limits. Since the structures are internal, ABI risk is low, but mismatches between header and implementation would corrupt authorizer setup.

## Test/Build Signals
Compilation of `auth.c` and `auth_none.c` is the primary signal. Functional coverage comes from the no-secret auth path and service authorizer construction tests described for `auth_none.c`.
