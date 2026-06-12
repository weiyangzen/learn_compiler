# Research: sources/linux/net/ceph/auth.c

## Purpose
Provides the generic Ceph authentication client dispatcher for legacy monitor auth and msgr2 auth. It negotiates protocol choice, delegates to auth-none or CephX operations, builds requests, handles replies, and manages service authorizers.

## Important APIs and Data Structures
The core object is `struct ceph_auth_client`, protected by `ac->mutex` and populated with a `struct ceph_auth_client_ops` implementation. Public APIs include `ceph_auth_init()`, `ceph_auth_destroy()`, `ceph_auth_reset()`, `ceph_auth_build_hello()`, `ceph_handle_auth_reply()`, `ceph_build_auth()`, `ceph_auth_get_request()`, service-authorizer helpers, and bad-method handling helpers.

## Control Flow
Legacy flow sends a hello listing `CEPH_AUTH_NONE` and `CEPH_AUTH_CEPHX`, decodes monitor reply, initializes the selected protocol, and calls protocol-specific `handle_reply()`. `-EAGAIN` means another request should be built. Msgr2 flow initializes protocol from key presence, encodes connection modes, handles multi-step replies, and obtains per-service authorizers with preferred/fallback connection modes.

## Dependencies
Depends on Ceph decode/encode helpers, auth-none and CephX backends, messenger connection mode constants, and entity-name/type strings.

## Integration Points
Used by monitor and messenger handshakes. Exports authorizer and signature-facing APIs for service connections. Protocol selection calls `ceph_auth_none_init()` or `ceph_x_init()`.

## Risks
All protocol ops assume initialization before use; bad negotiation can leave `ops` unset. Buffer sizing is strict and returns `-ERANGE`. Mode/protocol rejection paths decide whether the caller may retry or must fail the mount/session.

## Test/Build Signals
Validate both no-secret and CephX paths, legacy and msgr2 handshakes, bad protocol/mode replies, `-EAGAIN` loops, authorizer challenge/reply flows, and forced authorizer refresh.
