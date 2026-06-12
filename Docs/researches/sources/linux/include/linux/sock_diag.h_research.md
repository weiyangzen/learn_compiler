# Research: sources/linux/include/linux/sock_diag.h

## Purpose
This header defines the in-kernel socket diagnostic registration interface used by protocol families to expose socket state, memory/filter information, destroy notifications, and socket destruction through the `sock_diag` netlink subsystem.

## Important APIs/data structures
`struct sock_diag_handler` registers per-address-family callbacks for dump, get-info, and destroy operations. `struct sock_diag_inet_compat` registers compatibility handlers. Public helpers include `sock_diag_register()`, `sock_diag_unregister()`, `sock_diag_register_inet_compat()`, `sock_diag_unregister_inet_compat()`, `sock_diag_check_cookie()`, `sock_diag_save_cookie()`, `sock_diag_put_meminfo()`, `sock_diag_put_filterinfo()`, `sock_diag_broadcast_destroy()`, and `sock_diag_destroy()`.

## Control flow
Protocol code registers a handler keyed by `family`. Netlink requests later invoke the selected callback. `sock_gen_cookie()` disables preemption around `__sock_gen_cookie()` to produce a stable per-socket cookie. Destroy notifications first map a socket to a netlink multicast group with `sock_diag_destroy_group()`, then `sock_diag_has_destroy_listeners()` checks namespace listener state before broadcasting.

## Dependencies
It depends on netlink types, network namespaces, sockets, user namespaces, module ownership, and UAPI socket diagnostic definitions.

## Integration points
The header connects protocol implementations such as IPv4/IPv6 TCP and UDP diagnostics with netlink consumers and namespace-local diagnostic sockets.

## Risks
Destroy groups are only emitted for selected INET/INET6 TCP and UDP sockets; raw sockets and unknown protocols map to `SKNLGRP_NONE`. Cookie handling relies on callers preserving the two-word cookie correctly. Module owner fields must be accurate to avoid unloading active handlers.

## Test/build signals
Build signals are successful inclusion from protocol diagnostic modules. Runtime signals include netlink dump/get requests returning family-specific data and destroy broadcasts only when listeners are present.
