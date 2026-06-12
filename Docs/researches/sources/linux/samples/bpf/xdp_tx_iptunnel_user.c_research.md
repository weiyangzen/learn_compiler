# Research: sources/linux/samples/bpf/xdp_tx_iptunnel_user.c

## Purpose
- User-space loader and configurator for the XDP transmit IP tunnel sample, parsing VIP/tunnel options, updating maps, attaching XDP, and polling counters.

## Important APIs/Data Structures
- `int_exit()` detaches the XDP program on signal.
- `poll_stats()` reads the per-CPU `rxcnt` map and prints protocol counters.
- `parse_ipstr()` and `parse_ports()` parse command-line tunnel/VIP parameters.
- `main()` parses interface, mode, timeout, VIP, tunnel endpoints, MAC, and port range options; updates `vip2tnl`; attaches XDP; and polls stats.

## Control Flow
- The program loads the BPF object, obtains `rxcnt` and `vip2tnl` map fds, builds one or more VIP keys for the configured port range, and writes tunnel info values.
- It attaches the XDP program to the selected interface and records the program id for safe detach.
- It polls counters until interrupted or a timeout expires.

## Dependencies
- Depends on libbpf, XDP attach APIs, IP/MAC parsing, and the shared `xdp_tx_iptunnel_common.h` ABI.
- Requires root privileges and an XDP-capable interface.

## Integration Points
- Control plane for `xdp_tx_iptunnel_kern.c`.
- Populates the `vip2tnl` map that determines which VIP packets are encapsulated.

## Risks
- Incorrect byte order or port range parsing causes map lookups to miss.
- Force attach can replace existing XDP programs; cleanup relies on stored program id.

## Test/Build Signals
- Success is XDP attachment and periodic counter output when matching packets arrive.
- Failure prints option, map update, load, attach, or polling errors and exits non-zero.
