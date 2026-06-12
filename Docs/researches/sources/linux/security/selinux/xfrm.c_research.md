# Research: sources/linux/security/selinux/xfrm.c

## Purpose

`xfrm.c` implements SELinux hooks for labeled IPsec/XFRM policies and states. It allocates security contexts for XFRM objects, authorizes policy/state use and deletion, derives packet SIDs from XFRM paths, and enforces labeled or unlabeled association permissions.

## Important APIs/Data Structures

- Global `selinux_xfrm_refcount` tracks labeled XFRM objects.
- Context helpers: `selinux_authorizable_ctx()`, `selinux_authorizable_xfrm()`, `selinux_xfrm_alloc_user()`, `selinux_xfrm_free()`, and `selinux_xfrm_delete()`.
- Policy hooks: `selinux_xfrm_policy_lookup()`, `selinux_xfrm_policy_alloc()`, `selinux_xfrm_policy_clone()`, `selinux_xfrm_policy_free()`, and `selinux_xfrm_policy_delete()`.
- State hooks: `selinux_xfrm_state_alloc()`, `selinux_xfrm_state_alloc_acquire()`, `selinux_xfrm_state_free()`, `selinux_xfrm_state_delete()`, and `selinux_xfrm_state_pol_flow_match()`.
- Packet hooks: `selinux_xfrm_decode_session()`, `selinux_xfrm_skb_sid()`, `selinux_xfrm_sock_rcv_skb()`, and `selinux_xfrm_postroute_last()`.

## Control Flow

User-supplied XFRM contexts are validated for LSM/SELinux DOI and algorithm, copied into `xfrm_sec_ctx`, converted to SIDs, and authorized with `ASSOCIATION__SETCONTEXT`. Policy lookup checks flow SID against policy context with `POLMATCH`, translating `-EACCES` into `-ESRCH` for XFRM lookup semantics.

State/policy matching rejects labeled/unlabeled mismatches, requires the flow SID to equal the state SID, and checks `ASSOCIATION__SENDTO`. Ingress packet decoding scans the security path for labeled transforms and can require all labels to match. Egress SID extraction looks at the destination transform. Receive and postroute hooks enforce `RECVFROM` or `SENDTO` against a labeled peer SID or `SECINITSID_UNLABELED`.

## Dependencies

The file depends on Linux XFRM, sk_buff, dst, sec_path, IP protocol constants, allocation helpers, and atomics. SELinux dependencies include AVC permission checks, SID/context conversion, object security declarations, and association class/permission constants.

## Integration Points

XFRM core calls these hooks through LSM integration for policy/state allocation, cloning, deletion, lookup, flow matching, and packet labeling. `services.c` notifies XFRM on policy load, and SELinux network hooks use packet SID helpers to combine XFRM labels with NetLabel or socket checks.

## Risks

Length handling around flexible `xfrm_sec_ctx` allocations must include or exclude the terminating NUL consistently. Label mismatch logic is security-sensitive: unlabeled policies must not match labeled states and vice versa. Ingress multi-transform checks can reject packets with inconsistent labels. Refcount increments/decrements must balance across clone, alloc, and free paths.

## Test/Build Signals

Build signals require `CONFIG_SECURITY_NETWORK_XFRM` style networking support with SELinux. Runtime signals include labeled policy creation authorization, denied unauthorized context setting/deletion, correct policy lookup fallback to `-ESRCH`, packet SID decode for inbound and outbound IPsec, and no refcount leaks after policy/state teardown.
