# Research: sources/linux/net/ipv4/fou_core.c

## Purpose
`fou_core.c` implements Foo-over-UDP and GUE support for IPv4/IPv6 UDP tunnel sockets, Generic Netlink configuration, GRO receive/complete paths, tunnel transmit header construction, ICMP/error handling for GUE, per-network-namespace state, and module initialization. It is the central runtime implementation behind FOU/GUE, while generated netlink tables live in `fou_nl.c` and BPF kfunc registration lives in `fou_bpf.c`.

## Important APIs and Data Structures
- `struct fou` represents one configured UDP encapsulation endpoint. It owns a UDP socket, protocol/type/family/port/flags, list linkage, and RCU lifetime.
- `struct fou_cfg` is the parsed configuration used when creating, destroying, or querying a FOU socket.
- `struct fou_net` is per-netns state containing the configured FOU list and mutex.
- `fou_nl_add_doit()`, `fou_nl_del_doit()`, `fou_nl_get_doit()`, and `fou_nl_get_dumpit()` are Generic Netlink command handlers declared in `fou_nl.h`.
- `fou_encap_hlen()`, `gue_encap_hlen()`, `__fou_build_header()`, and `__gue_build_header()` are exported for tunnel encapsulation users.
- `fou_iptun_ops` and `gue_iptun_ops` register IP tunnel encapsulation operations when `CONFIG_NET_FOU_IP_TUNNELS` is enabled.
- `fou_nl_family` binds the generated policy and ops from `fou_nl.c` to the FOU Generic Netlink family.

## Control Flow
Receive path setup starts in `fou_create()`: it opens a UDP socket with `udp_sock_create()`, allocates `struct fou`, selects direct FOU or GUE callbacks, stores the object as UDP tunnel socket user data, calls `setup_udp_tunnel_sock()`, and inserts the object into the per-netns list. Direct FOU receive strips only UDP via `fou_recv_pull()` and returns the configured inner protocol as a negative value to UDP tunnel dispatch. GUE receive validates the GUE version, optional header length, flags, private remote-checksum option, and control bit before stripping UDP/GUE and returning the inner protocol.

The GRO path mirrors the receive path. `fou_gro_receive()` clears the encapsulation mark, flags the packet as FOU, looks up offload callbacks for the configured protocol, and delegates. `gue_gro_receive()` parses GUE, handles direct-encap version 1, validates and compares options for aggregation, processes remote checksum metadata, and delegates to the inner protocol GRO handler. Complete callbacks restore inner header information after delegated completion.

The control-plane flow is Generic Netlink based. `parse_nl_config()` converts attributes into `struct fou_cfg`, validating family, peer/local address combinations, peer port requirements, and ifindex binding rules. Add/delete call create/destroy. Get and dump walk the per-netns list under `fou_lock` and serialize attributes with `fou_fill_info()` and `fou_dump_info()`.

Transmit integration is split into reusable helpers and optional tunnel ops. `__fou_build_header()` handles tunnel offload state and chooses a UDP source port. `__gue_build_header()` additionally pushes and fills the GUE header, including remote-checksum private data when requested. The `CONFIG_NET_FOU_IP_TUNNELS` block wraps those helpers with UDP header construction and error dispatch.

Module init registers per-netns state, Generic Netlink family, BPF kfuncs, and IP tunnel encap ops in order. Exit unregisters tunnel ops, netlink family, and per-netns state, releasing configured sockets during per-netns teardown.

## Dependencies
- UDP tunnel APIs: `udp_sock_create()`, `setup_udp_tunnel_sock()`, `udp_tunnel_sock_release()`.
- Generic Netlink: `genl_register_family()`, generated `fou_nl_policy`, generated `fou_nl_ops`, and UAPI attributes in `<uapi/linux/fou.h>`.
- GRO/offload infrastructure: `inet_offloads`, `inet6_offloads`, `call_gro_receive()`, and `gro_remcsum`.
- Tunnel APIs: `struct ip_tunnel_encap`, `ip_tunnel_encap_add_ops()`, `iptunnel_handle_offloads()`, `iptunnel_pull_offloads()`.
- IP/IPv6 headers and UDP checksum helpers for packet mutation.
- BPF registration through `register_fou_bpf()`.

## Integration Points
- `fou_nl.c` supplies the generated command table and attribute policy consumed by `fou_nl_family`.
- `fou_bpf.c` supplies TC-BPF kfunc registration during module init.
- IP tunnel drivers call exported FOU/GUE header length and build helpers, either directly or through registered encap ops.
- UDP tunnel receive dispatch uses the negative protocol returns from `fou_udp_recv()` and `gue_udp_recv()`.
- Inner protocol GRO and error paths integrate through `inet_offloads`, `inet6_offloads`, and `inet_protos`.
- Per-netns cleanup is tied to `register_pernet_device()` so all sockets are released when a namespace exits.

## Risks
- Packet parsing is highly length-sensitive. Each `pskb_may_pull()` or GRO pull boundary protects against malformed headers; regressions can become out-of-bounds reads or incorrect protocol dispatch.
- Remote checksum option handling changes skb checksum state and must remain synchronized between normal receive, GRO receive, and transmit construction.
- `fou_add_to_port_list()` uses configuration equality to avoid duplicates; incomplete comparison logic could allow conflicting sockets or reject valid configurations.
- The list is protected by a mutex while sockets use RCU user data. Lifetime changes must preserve RCU grace periods because receive callbacks can run concurrently with destroy.
- GUE error handling deliberately rejects direct UDP encapsulation to avoid recursion; changes around `gue_err()` need careful protocol recursion review.
- Build behavior differs with `CONFIG_IPV6` and `CONFIG_NET_FOU_IP_TUNNELS`, so code paths can be missed by narrow builds.

## Test and Build Signals
- Build should cover FOU with and without `CONFIG_IPV6` and with and without `CONFIG_NET_FOU_IP_TUNNELS`.
- Netlink tests should add, get, dump, and delete FOU and GUE ports, including IPv4/IPv6 local/peer address combinations and duplicate detection.
- Packet tests should validate direct FOU decapsulation, GUE version 0 and version 1 decapsulation, invalid flags, control messages, and remote-checksum behavior.
- GRO tests should verify aggregation eligibility, option mismatch flushing, and inner protocol completion for IPIP, IPv6, and GRE.
- Tunnel transmit tests should verify UDP/GUE header construction, automatic source port selection, checksum flags, and GUE remote checksum private option layout.
