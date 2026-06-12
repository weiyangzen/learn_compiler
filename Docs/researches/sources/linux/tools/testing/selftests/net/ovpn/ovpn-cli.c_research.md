# Research: sources/linux/tools/testing/selftests/net/ovpn/ovpn-cli.c

## Purpose
This C helper is the userspace control program for the OpenVPN selftests. It creates/deletes ovpn netdevices, opens UDP/TCP sockets, registers peers, configures keepalive and keys, queries peer/key state, swaps keys, and listens to ovpn multicast notifications.

## Important APIs/Data Structures
Important structures are `struct nl_ctx`, `struct ovpn_ctx`, `struct ovpn_link_req`, and `struct mcast_handler_args`. The command enum covers `new_iface`, `del_iface`, `listen`, `connect`, `new_peer`, `new_multi_peer`, `set_peer`, `del_peer`, `get_peer`, `new_key`, `del_key`, `get_key`, `swap_keys`, and `listen_mcast`. Netlink helpers include `nl_ctx_alloc_flags`, `ovpn_nl_msg_send`, `ovpn_new_peer`, `ovpn_new_key`, `ovpn_get_peer`, and RTNL helpers for link creation.

## Control Flow
`main()` parses the command, validates arguments into `struct ovpn_ctx`, then `ovpn_run_cmd()` executes the requested operation. Interface commands use RTNL; peer/key/status commands use the ovpn generic netlink family; TCP listen/connect commands keep sockets alive by daemonizing and pausing after registration.

## Dependencies
It depends on Linux ovpn UAPI headers, libnl generic netlink, RTNL, mbedTLS base64 decoding, standard sockets, and kselftest headers. Runtime behavior requires the kernel ovpn driver and valid key/peer files supplied by the shell tests.

## Integration Points
The OpenVPN Bash tests invoke this binary for every kernel control operation. The peer text files feed `new_multi_peer` and `listen`; `data64.key` feeds `new_key`; JSON notification tests validate the kernel events produced after this tool mutates peers.

## Risks
Argument validation is command-specific and several paths depend on errno state after `strtoul`. Long-running socket commands daemonize, so failed cleanup can leave processes or sockets alive. Netlink attribute layout must stay aligned with `linux/ovpn.h`, and key-file format assumptions are strict.

## Test/Build Signals
Build signals are successful compilation/linking with libnl and mbedTLS. Runtime signals include clear stderr on extended ACK errors, successful peer/key query output, TCP send/receive log lines, and zero exit status from each shell-stage command wrapper.
