# Research: sources/linux/tools/testing/selftests/net/mptcp/pm_nl_ctl.c

## Purpose

`pm_nl_ctl.c` is a selftest command-line client for the MPTCP path-manager generic netlink family. It can add, delete, dump, and change PM endpoints; set or get limits; announce and remove addresses for a live token; create and destroy userspace-managed subflows; capture PM events; and hold an MPTCP listener.

## Important APIs and Data Structures

- Netlink setup: `init_genl_req()`, `do_nl_req()`, `resolve_mptcp_pm_netlink()`, and `genl_parse_getfamily()` build generic netlink requests and discover the MPTCP PM family and event multicast group.
- Error handling: `nl_error()` prints kernel error code, extack message, and extack offset before causing command failure.
- Endpoint commands: `add_addr()`, `del_addr()`, `get_addr()`, `dump_addrs()`, `flush_addrs()`, and `set_flags()`.
- Live userspace PM commands: `announce_addr()` (`ann`), `remove_addr()` (`rem`), `csf()` for `MPTCP_PM_CMD_SUBFLOW_CREATE`, and `dsf()` for `MPTCP_PM_CMD_SUBFLOW_DESTROY`.
- Event capture: `capture_events()` subscribes to `MPTCP_PM_EV_GRP_NAME` and prints compact `type:<n>,field:value` records to stderr.
- Output helpers: `print_addr()`, `print_addrs()`, and `print_limits()` format kernel replies for shell tests.

## Control Flow

`main()` opens a `NETLINK_GENERIC` socket, resolves the MPTCP PM family, then dispatches on `argv[1]`. Most commands allocate a fixed-size aligned stack buffer, initialize a generic netlink header, append nested `rtattr` attributes, send the request, and either wait for ACK or parse the reply.

Address-building logic detects IPv4 versus IPv6 with `inet_pton()`, sets family attributes, optional IDs, ports, flags, devices, and remote address nests as required by the command. Dump/get operations parse returned nested address attributes and print one endpoint per line. `events` is long-running: it joins the PM event multicast group, blocks in `select()`, receives events, decodes known MPTCP attributes, and emits a line per event. `listen` is not a netlink command; it creates an MPTCP socket, binds/listens on the requested address and port, and pauses until killed so listener-related tests have a peer.

## Dependencies

- Linux generic netlink headers and MPTCP UAPI from `"linux/mptcp.h"`.
- Netlink attribute constants such as `MPTCP_PM_CMD_*`, `MPTCP_PM_ATTR_*`, `MPTCP_PM_ADDR_ATTR_*`, and event flags.
- `IPPROTO_MPTCP` socket support for `listen`.
- Standard networking APIs: `inet_pton`, `inet_ntop`, `if_nametoindex`, `socket`, `sendto`, `recvfrom`, and `setsockopt`.

## Integration Points

`mptcp_lib.sh` wraps this binary for PM endpoint operations when tests are not using `ip mptcp`. `mptcp_join.sh` and `userspace_pm.sh` use `events`, `ann`, `rem`, `csf`, `dsf`, `dump token`, and `get token` heavily. `pm_netlink.sh` uses it as the primary backend for endpoint and limit API validation.

## Risks

- The program manually constructs netlink messages in 1024-byte buffers; new attributes or large replies may require buffer-size review.
- Some numeric fields are copied in host order according to current kernel API expectations; changing UAPI endianness assumptions would break compatibility.
- `capture_events()` prints to stderr, which is intentional for shell redirection but easy to miss for direct users.
- `strtok()` mutates flag argument strings in `add_addr()` and `set_flags()`.
- `listen` blocks with `pause()` until externally killed; harness cleanup must terminate it.

## Test and Build Signals

The binary should compile with the kernel selftest build against Linux netlink and MPTCP headers. Runtime command failures exit through `error(1, ...)`. Successful command output is consumed by exact-output shell tests, while event output is parsed by `mptcp_lib_evts_get_info()`.
