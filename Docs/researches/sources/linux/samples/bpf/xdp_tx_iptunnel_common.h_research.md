# Research: sources/linux/samples/bpf/xdp_tx_iptunnel_common.h

## Purpose
- Shared kernel/user header defining VIP lookup keys and tunnel endpoint information for the XDP transmit IP tunnel sample.

## Important APIs/Data Structures
- `MAX_IPTNL_ENTRIES` sets the maximum number of VIP-to-tunnel map entries.
- `struct vip` keys entries by address family, protocol, destination address, and destination port.
- `struct iptnl_info` stores tunnel family, source/destination tunnel addresses, and destination MAC.

## Control Flow
- There is no executable flow; this file defines the map ABI shared by the BPF object and user loader.

## Dependencies
- Depends on Linux address-family and integer type definitions from including files.
- Consumers must agree on network byte order for addresses and ports.

## Integration Points
- Included by `xdp_tx_iptunnel_kern.c` and `xdp_tx_iptunnel_user.c`.
- Defines the key/value layout for the `vip2tnl` BPF hash map.

## Risks
- Any layout change breaks existing user/kernel map updates.
- Byte-order mistakes in user-provided keys can cause silent lookup misses.

## Test/Build Signals
- Build signal is successful inclusion in both BPF and user-space code.
- Runtime signal is successful lookup of user-populated `vip2tnl` entries by the XDP program.
