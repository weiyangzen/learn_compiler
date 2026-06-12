# Research: sources/linux/samples/bpf/xdp_router_ipv4.bpf.c

## Purpose
- XDP IPv4 router sample that uses LPM route lookup, ARP/MAC maps, exact-match caching, devmap redirect, and shared sample counters.

## Important APIs/Data Structures
- `struct trie_value`, `union key_4`, `struct arp_entry`, and `struct direct_map` define route and neighbor state.
- `lpm_map` stores route prefixes; `arp_table` maps IPv4 addresses to destination MACs; `exact_match` caches direct entries; `tx_port` is the redirect devmap.
- `xdp_router_ipv4_prog()` parses Ethernet/VLAN/IP, updates `rx_cnt`, rewrites MAC addresses, and calls `bpf_redirect_map()`.
- Shared counter helpers and `struct datarec` come from `xdp_sample.bpf.h` and `xdp_sample_shared.h`.

## Control Flow
- The program counts each packet, passes ARP, handles IPv4, and drops unsupported or unresolved packets.
- For IPv4, it first checks an exact-match cache; otherwise it builds a 32-bit LPM key and looks up the route trie.
- It resolves destination MAC directly or via gateway ARP entry, passes packets that should trigger ARP discovery, rewrites Ethernet addresses, and redirects through `tx_port`.

## Dependencies
- Depends on XDP, devmap redirect, LPM trie maps, hash maps, shared XDP sample counter maps, and BTF/vmlinux types.
- Requires user space to mirror route and neighbor state into maps.

## Integration Points
- Loaded by `xdp_router_ipv4_user.c`, which populates route/ARP/devmap state and uses `xdp_sample_user.c` for statistics.
- The map names are the ABI for route synchronization and stats collection.

## Risks
- Route and ARP map state can lag kernel routing state, causing drops or passes for ARP discovery.
- Only IPv4 routing is implemented; VLAN support is minimal and policy routing is not represented.

## Test/Build Signals
- Runtime signal is XDP redirect counters increasing and packets forwarded according to route maps.
- Build signal is BPF object verification with LPM trie/devmap definitions accepted.
