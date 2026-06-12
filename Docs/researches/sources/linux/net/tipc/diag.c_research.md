# Research: sources/linux/net/tipc/diag.c

## Purpose
`diag.c` registers AF_TIPC support with the Linux `sock_diag` netlink subsystem so userspace can dump TIPC socket diagnostic information. It is a small module-level bridge from generic sock_diag requests to TIPC socket walking and TIPC-specific diagnostic record filling.

## Important APIs/data structures
- `__tipc_diag_gen_cookie()` wraps `sock_diag_save_cookie()` and returns a 64-bit socket cookie.
- `__tipc_add_sock_diag()` creates a netlink answer header and delegates record filling to `tipc_sk_fill_sock_diag()`.
- `tipc_diag_dump()` walks TIPC sockets through `tipc_nl_sk_walk()`.
- `tipc_sock_diag_handler_dump()` validates the request and starts a netlink dump when `NLM_F_DUMP` is set.
- `tipc_sock_diag_handler` registers `.family = AF_TIPC` and `.dump = tipc_sock_diag_handler_dump`.

## Control flow
Module init calls `sock_diag_register()`. A userspace sock_diag dump request reaches `tipc_sock_diag_handler_dump()`, which checks that the netlink message contains `struct tipc_sock_diag_req`. For dump requests, it configures `netlink_dump_control` with TIPC dump start, dump, and done callbacks and starts the dump on `net->diag_nlsk`. During dumping, `tipc_diag_dump()` walks sockets and calls `__tipc_add_sock_diag()` per socket. That function opens an `SOCK_DIAG_BY_FAMILY` answer, asks socket code to fill TIPC details, and closes the netlink message.

## Dependencies
The file depends on `core.h`, `socket.h`, `<linux/sock_diag.h>`, and `<linux/tipc_sockets_diag.h>`. It uses TIPC socket internals through `struct tipc_sock`, TIPC netlink dump helpers, generic netlink dump control, and sock_diag registration.

## Integration points
- Exposes TIPC socket state to the standard `NETLINK_SOCK_DIAG` interface.
- Relies on socket code for actual diagnostic payload construction and socket iteration.
- Module metadata aliases AF_TIPC sock_diag requests to this module.

## Risks
- Request validation only checks netlink payload length before casting to `struct tipc_sock_diag_req`; future request extensions must preserve compatibility.
- `__tipc_diag_gen_cookie()` type-puns a two-element `u32` array as `u64`, which is conventional here but sensitive to alignment assumptions.
- Errors from `tipc_sk_fill_sock_diag()` are returned after `nlmsg_put_answer()`; callers depend on the dump framework to handle partial skb capacity.

## Test/build signals
- Build requires TIPC socket diagnostic configuration and headers.
- Runtime checks include `ss`/sock_diag dump requests for AF_TIPC sockets, malformed short requests returning `-EINVAL`, and non-dump requests returning `-EOPNOTSUPP`.
- Diagnostic tests should include sockets with and without group state because group-specific details are filled outside this file.
