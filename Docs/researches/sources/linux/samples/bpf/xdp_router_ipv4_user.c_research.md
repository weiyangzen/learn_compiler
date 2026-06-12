# Research: sources/linux/samples/bpf/xdp_router_ipv4_user.c

## Purpose
- User-space control plane for the XDP IPv4 router sample, synchronizing kernel route/neighbor state into BPF maps and displaying shared XDP statistics.

## Important APIs/Data Structures
- `recv_msg()`, `read_route()`, and `get_route_table()` query netlink route state.
- `read_arp()` and `get_arp_table()` query neighbor/ARP state.
- `monitor_routes_thread()` subscribes to netlink changes and refreshes BPF maps.
- `usage()` documents sample options; `main()` loads the skeleton, initializes sample stats, attaches XDP, starts the monitor thread, and runs the stats loop.
- Global map fds `lpm_map_fd`, `arp_table_map_fd`, `exact_match_map_fd`, and `tx_port_map_fd` are populated from the skeleton.

## Control Flow
- `main()` sets libbpf strict mode, opens/loads the skeleton, initializes shared sample maps, parses options, resolves interfaces, attaches XDP to each, and starts netlink monitoring.
- The route monitor receives netlink updates, rebuilds or updates route and ARP maps, and exits when the main loop finishes.
- Statistics are printed through `sample_run()` using masks selected by options.

## Dependencies
- Depends on libbpf skeleton for `xdp_router_ipv4.bpf.c`, pthreads, rtnetlink, interface lookup, and shared `xdp_sample_user` helpers.
- Requires root privileges and XDP-capable interfaces.

## Integration Points
- Control plane for the BPF router object and consumer of the shared XDP sample statistics library.
- Keeps BPF forwarding maps aligned with the kernel's route and neighbor tables.

## Risks
- Netlink parsing is detailed and easy to desynchronize from kernel route semantics such as metrics, gateways, and address families.
- Threaded map updates race with packet forwarding, so transient drops are expected during route churn.
- Force/generic XDP options can change live interface behavior.

## Test/Build Signals
- Success is XDP attachment to requested interfaces, route-monitor thread startup, and periodic stats output.
- Failure paths print skeleton, map fd, interface, thread, or sample-run errors and exit non-zero.
