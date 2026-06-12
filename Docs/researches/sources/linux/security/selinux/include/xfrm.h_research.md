# Research: sources/linux/security/selinux/include/xfrm.h

## Purpose

This header declares SELinux support for XFRM/IPsec LSM hooks. It abstracts security-context allocation, cloning, deletion, policy lookup, state/policy/flow matching, packet SID extraction, and policy-load route-cache invalidation.

## Important APIs/Data Structures

- Policy context APIs: `selinux_xfrm_policy_alloc()`, `selinux_xfrm_policy_clone()`, `selinux_xfrm_policy_free()`, and `selinux_xfrm_policy_delete()`.
- State APIs: `selinux_xfrm_state_alloc()`, `selinux_xfrm_state_alloc_acquire()`, `selinux_xfrm_state_free()`, and `selinux_xfrm_state_delete()`.
- Decision helpers: `selinux_xfrm_policy_lookup()`, `selinux_xfrm_state_pol_flow_match()`, `selinux_xfrm_sock_rcv_skb()`, `selinux_xfrm_postroute_last()`, `selinux_xfrm_decode_session()`, and `selinux_xfrm_skb_sid()`.
- `selinux_xfrm_refcount` indicates whether XFRM security policy is active when `CONFIG_SECURITY_NETWORK_XFRM` is enabled.

## Control Flow

When XFRM support is built in, callers use the exported functions to allocate and compare XFRM security contexts and to check inbound/outbound packets against socket SIDs. `selinux_xfrm_enabled()` reads the atomic refcount to determine whether the hook work is needed. On policy load, `selinux_xfrm_notify_policyload()` walks network namespaces and bumps route generation IDs so cached routing decisions are refreshed.

When XFRM support is disabled, inline stubs allow callers to compile while returning permissive/no-label defaults: checks succeed, decoded SIDs become `SECSID_NULL`, and notify does nothing.

## Dependencies

The header depends on XFRM networking headers, flow types, `sk_buff`, and LSM audit data. It relies on `SECSID_NULL` from `security.h` being available through surrounding include order or dependent declarations.

## Integration Points

It is used by SELinux networking hooks and XFRM integration code to connect SELinux SIDs to IPsec policy/state metadata. The policy-load notification integrates with network namespace route cache invalidation.

## Risks

The disabled stubs intentionally bypass XFRM-specific enforcement; build configuration must match the intended security model. The enabled path relies on global `net_rwsem` traversal during policy-load notification, so route generation changes must remain synchronized with networking core expectations. Callers must handle `SECSID_NULL` as "no XFRM label" rather than a valid peer label.

## Test/Build Signals

Build coverage should include both `CONFIG_SECURITY_NETWORK_XFRM=y` and disabled configurations. Runtime signals include IPsec policy/state creation with SELinux contexts, packet receive/postroute decisions, route cache refresh after policy reload, and no unresolved references from the stub configuration.
