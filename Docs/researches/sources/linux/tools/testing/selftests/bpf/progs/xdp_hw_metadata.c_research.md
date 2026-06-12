# Research: sources/linux/tools/testing/selftests/bpf/progs/xdp_hw_metadata.c

## Purpose
This XDP fragments program forwards selected UDP packets to AF_XDP while exporting hardware metadata into the XDP metadata area. It also counts skipped, failed, and redirected packets.

## Important APIs/Data Structures
It defines an `xsk` `BPF_MAP_TYPE_XSKMAP` and globals `pkts_skip`, `pkts_fail`, and `pkts_redir`. It uses `struct xdp_meta` from `xdp_metadata.h` and kfuncs `bpf_xdp_metadata_rx_timestamp`, `bpf_xdp_metadata_rx_hash`, and `bpf_xdp_metadata_rx_vlan_tag`.

## Control Flow
The program parses optional VLAN headers, IPv4 or IPv6 UDP, and filters for destination UDP port 9091. It reserves metadata with `bpf_xdp_adjust_meta`, validates the metadata window, records software TAI time, attempts each hardware metadata kfunc, sets `hint_valid` bits on success, increments counters, and redirects to `xsk[rx_queue_index]`.

## Dependencies
It depends on `vmlinux.h`, `xdp_metadata.h`, endian helpers, XDP metadata kfunc support, AF_XDP map support, and XDP frags attachment.

## Integration Points
The userspace hardware metadata selftest fills the XSK map and reads AF_XDP frames plus the metadata area. The global counters provide additional diagnostics for pass/fail paths.

## Risks
Hardware metadata kfunc support varies by driver. VLAN parsing handles at most two tags and packet parsing is intentionally narrow. Metadata area adjustment must be revalidated after helper calls because packet pointers can change.

## Test/Build Signals
Expected signals are successful load on a kernel/driver that supports metadata kfuncs, `pkts_redir` increments for UDP:9091 traffic, and populated `xdp_meta` fields or error codes per metadata feature.
