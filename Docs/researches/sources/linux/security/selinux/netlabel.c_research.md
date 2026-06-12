# Research: sources/linux/security/selinux/netlabel.c

## Purpose

This file is the SELinux glue layer for NetLabel. It translates between SELinux SIDs and NetLabel security attributes, caches socket NetLabel attributes, labels outbound packets and sockets, extracts inbound packet labels, and performs receive-side access checks.

## Important APIs/Data Structures

- Socket attribute helpers: `selinux_netlbl_sock_genattr()`, `selinux_netlbl_sock_getattr()`, `selinux_netlbl_sk_security_free()`, and `selinux_netlbl_sk_security_reset()`.
- Packet helpers: `selinux_netlbl_skbuff_getsid()`, `selinux_netlbl_skbuff_setsid()`, and `selinux_netlbl_err()`.
- Connection helpers: `selinux_netlbl_inet_conn_request()`, `selinux_netlbl_inet_csk_clone()`, `selinux_netlbl_sctp_assoc_request()`, `selinux_netlbl_sctp_sk_clone()`, `selinux_netlbl_socket_post_create()`, and connect wrappers.
- Enforcement helpers: `selinux_netlbl_sock_rcv_skb()` and `selinux_netlbl_socket_setsockopt()`.
- State is stored in `struct sk_security_struct` fields such as `sid`, `sclass`, `nlbl_state`, and `nlbl_secattr`.

## Control Flow

Inbound packets call NetLabel to extract attributes, then `security_netlbl_secattr_to_sid()` maps them to a SID, optionally caching the result through NetLabel's cache. Receive checks compare the socket SID against the NetLabel SID using socket-class-specific `RECVFROM` permissions. Outbound paths reuse a socket's cached secattr when possible or generate one from the SID via `security_netlbl_sid_to_secattr()`, then set packet/socket/connection attributes with NetLabel APIs. Socket post-create may mark the socket as fully labeled or as requiring per-packet labeling when a destination address is needed.

## Dependencies

The file depends on NetLabel core APIs, IP/IPv6 helpers, SCTP/request-socket structures through declarations available in networking headers, SELinux `objsec.h`, `security.h`, and AVC permission checks.

## Integration Points

It is called from SELinux socket, packet, SCTP, and connection hooks. It integrates with MLS through the security-server NetLabel conversion functions and with the AVC through `avc_has_perm()` receive checks. Cache invalidation delegates to `netlbl_cache_invalidate()`.

## Risks

Socket locking is required around operations that inspect or modify live socket options; the file has separate locked and unlocked connect variants. `selinux_netlbl_socket_setsockopt()` prevents users from removing in-place labels by replacing IP options, so incorrect option detection would be a security regression. Label absence is mapped to `SECINITSID_UNLABELED` for receive checks, while disabled NetLabel returns `SECSID_NULL` in packet SID lookup; callers must distinguish those meanings.

## Test/Build Signals

Build signals include NetLabel-enabled networking configurations and IPv6/SCTP combinations. Runtime signals include CIPSO/NetLabel packet labeling, inbound denial causing `netlbl_skbuff_err()`, socket `setsockopt()` denial when labels would be removed, and successful state transitions among `NLBL_UNSET`, `NLBL_REQSKB`, `NLBL_LABELED`, and `NLBL_CONNLABELED`.
