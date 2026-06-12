# Research: sources/linux/tools/testing/selftests/bpf/progs/xdp_flowtable.c

## Purpose
This XDP fragments program tests BPF flowtable lookup from XDP. It parses IPv4 and IPv6 packets, builds a `bpf_fib_lookup` tuple, calls the flowtable kfunc, and counts successful lookups.

## Important APIs/Data Structures
The local `struct bpf_flowtable_opts___local` carries lookup errors. `bpf_xdp_flow_lookup` is declared as a kfunc. The `stats` array map stores a single counter. `struct flow_ports___local` preserves BTF access indexing for L4 ports.

## Control Flow
The entry program validates Ethernet bounds, switches on EtherType, rejects fragmented IPv4, IPv4 options, low TTL/hop-limit packets, and TCP FIN/RST packets, then fills address, protocol, length, and port fields in `struct bpf_fib_lookup`. If `bpf_xdp_flow_lookup` returns a tuple hash, the program increments `stats[0]` and passes the packet.

## Dependencies
It depends on `vmlinux.h`, BPF kfunc support, endian helpers, XDP frags support, IPv4/IPv6/TCP header definitions, and `BPF_NO_KFUNC_PROTOTYPES`.

## Integration Points
Userspace tests load `xdp_flowtable_do_lookup` and inspect the `stats` map after sending packets that should or should not hit the flowtable. Kernel flowtable and conntrack configuration determine whether lookups can succeed.

## Risks
The parser handles only basic L3/L4 layouts and does not process IPv6 extension headers. Kfunc availability is kernel-config dependent, and lookup success depends on external network state.

## Test/Build Signals
Build success requires the flowtable kfunc symbol to resolve during BPF load. Runtime success is `stats[0]` incrementing only when `bpf_xdp_flow_lookup` returns non-null.
