# Research: sources/linux/security/selinux/include/netlabel.h

## Purpose
`netlabel.h` declares SELinux integration with the Linux NetLabel subsystem and provides no-op fallbacks when NetLabel is disabled. It covers packet SID extraction/application, socket label state, connection setup, SCTP cloning, receive checks, and socket option/connect handling.

## Important APIs/Data Structures
With `CONFIG_NETLABEL`, APIs include `selinux_netlbl_cache_invalidate()`, `selinux_netlbl_err()`, `selinux_netlbl_sk_security_free()`, `selinux_netlbl_sk_security_reset()`, `selinux_netlbl_skbuff_getsid()`, `selinux_netlbl_skbuff_setsid()`, `selinux_netlbl_sctp_assoc_request()`, `selinux_netlbl_inet_conn_request()`, `selinux_netlbl_inet_csk_clone()`, `selinux_netlbl_sctp_sk_clone()`, `selinux_netlbl_socket_post_create()`, `selinux_netlbl_sock_rcv_skb()`, `selinux_netlbl_socket_setsockopt()`, `selinux_netlbl_socket_connect()`, and `selinux_netlbl_socket_connect_locked()`. Related state lives in `struct sk_security_struct` from `objsec.h`.

## Control Flow
Callers can invoke NetLabel helpers unconditionally. In enabled builds, implementations update or consult NetLabel state for sockets and packets. In disabled builds, getters return `NETLBL_NLTYPE_NONE` and `SECSID_NULL`, setters/checks return success, and cleanup/reset helpers return immediately.

## Dependencies
The header depends on Linux networking types, `sk_buff`, `sock`, `request_sock`, SCTP structures, and local `avc.h` and `objsec.h`.

## Integration Points
`hooks.c` uses these helpers in socket creation, connection setup, receive path checks, peer label determination, SCTP association setup, socket options, and connect paths. The helpers cooperate with peer-label checks and XFRM/secmark/network SID logic.

## Risks
The disabled fallback intentionally bypasses NetLabel-specific behavior, so enforcement must still be correct through other SELinux checks. Enabled code must synchronize socket label state with packet labels and avoid stale peer labels across clone/connect paths. SCTP and IPv4/IPv6 combinations create configuration-sensitive coverage.

## Test/Build Signals
Build signals include `CONFIG_NETLABEL=y` and `n` compilation. Runtime signals include labeled packet send/receive, CIPSO/NetLabel policy behavior, SCTP association labeling, socket connect labeling, and cache invalidation after NetLabel or policy changes.
