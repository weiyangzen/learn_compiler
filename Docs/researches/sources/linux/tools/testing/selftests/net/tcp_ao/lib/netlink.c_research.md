# Research: sources/linux/tools/testing/selftests/net/tcp_ao/lib/netlink.c

## Purpose

`lib/netlink.c` implements the TCP-AO selftest library's rtnetlink helpers for creating veth pairs, assigning IP addresses, adding routes, bringing links up, and creating VRF devices.

## Important APIs and Data Structures

Public APIs are `add_veth`, `ip_addr_add`, `ip_route_add_vrf`, `ip_route_add`, `link_set_up`, and `add_vrf`. Internal helpers include `netlink_sock`, `netlink_check_answer`, `rtattr_hdr`, `rtattr_pack`, `_rtattr_begin`, `rtattr_begin`, `rtattr_end`, `veth_pack_peerb`, `__add_veth`, `__ip_addr_add`, `__ip_route_add`, `__link_set_up`, and `__add_vrf`.

Each operation builds a stack request containing `struct nlmsghdr`, the relevant rtnetlink payload (`ifinfomsg`, `ifaddrmsg`, or `rtmsg`), and a fixed `MAX_PAYLOAD` attribute buffer. `union tcp_addr` carries IPv4/IPv6 addresses from the higher-level harness.

## Control Flow

Each public helper opens a NETLINK_ROUTE socket, seeds a sequence number, calls the corresponding `__` helper to compose and send one rtnetlink request, checks the `NLMSG_ERROR` acknowledgment, closes the socket, and returns the kernel error code. Attribute helpers pack nested `IFLA_LINKINFO`, veth peer, route destination/source, VRF table, and namespace-fd attributes.

## Dependencies

The file depends on Linux rtnetlink, veth, VRF, random, and interface-index UAPI headers, libc netlink sockets, `if_nametoindex`, and `randomize_buffer`/logging from `aolib.h`.

## Integration Points

These helpers are used by TCP-AO setup and feature probes to create isolated network topologies without shelling out to `ip`. They are also used by key-management VRF tests and benchmark route/address setup.

## Risks

The helpers use a fixed attribute buffer and minimal ACK parsing, so larger future attributes or detailed extack diagnostics are not surfaced. Some public helpers treat existing routes/addresses as acceptable at call sites, but this file simply returns kernel errors. Interface names, namespace fds, and ifindexes must be valid in the current namespace context.

## Test and Build Signals

Build success requires Linux netlink headers. Runtime signals are successful veth/VRF creation, link-up transitions, address assignment, route installation, or expected negative errno values such as `-EEXIST` or `-EOPNOTSUPP` handled by callers.
