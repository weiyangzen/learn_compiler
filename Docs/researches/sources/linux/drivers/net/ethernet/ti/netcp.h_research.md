# Research: sources/linux/drivers/net/ethernet/ti/netcp.h

## Purpose
`netcp.h` is the local public interface for the TI Keystone NetCP core and its pluggable modules. It defines netdevice private state, module callbacks, TX pipe management, RX/TX hook registration, packet metadata, address tracking, stats, and SGMII/XGBE helper prototypes.

## Important APIs/Data Structures
- `struct netcp_tx_pipe` describes a DMA TX channel and queue used by modules to claim packet transmission.
- `struct netcp_addr` and `enum netcp_addr_type` represent addresses propagated to modules.
- `struct netcp_stats` stores RX/TX counters with `u64_stats_sync`.
- `struct netcp_intf` is the per-netdevice core state containing queues, pools, NAPI structs, hook lists, module list, address list, DMA settings, and stats.
- `struct netcp_packet` carries skb, EPIB/PS data, eflags, selected TX pipe, timestamp callbacks, and RX timestamp state through hooks.
- `netcp_push_psdata()` appends protocol-specific words from the end of the fixed PS data area.
- `netcp_align_psdata()` computes padding needed for requested byte alignment.
- `struct netcp_module` defines module lifecycle, netdevice, address, VLAN, ioctl, RX mode, and hardware timestamp callbacks.
- Declares module registration, interface data lookup, TX pipe, hook registration, SGMII, and XGBE helper APIs.

## Control Flow
Modules register a `struct netcp_module`; the core probes module instances and attaches them to interfaces. Modules register ordered TX/RX hooks. On TX, hooks inspect and modify `struct netcp_packet`, choose a `netcp_tx_pipe`, and add PS data if needed. On RX, hooks process packet metadata before the core submits the skb. Address/VLAN/RX-mode changes are swept by the core and delivered to module callbacks.

## Dependencies
Includes Linux netdevice, TI Keystone Navigator DMA types, and `u64_stats_sync`. It references `struct kernel_hwtstamp_config`, `struct netlink_ext_ack`, and `struct ifreq` through included kernel networking headers in the build context.

## Integration Points
Implemented primarily by `netcp_core.c`. Ethernet switch, SGMII, and other NetCP modules use this header to attach to the core, register hooks, manage TX pipes, and receive address/VLAN/timestamp operations. Hardware integration is through KNAV DMA pools/queues and module-specific switch/serdes code.

## Risks
Hook ordering is central to packet behavior; modules must coordinate `order` values and ensure exactly one TX hook claims a packet by setting `tx_pipe`. `netcp_push_psdata()` grows PS data from the end of a fixed array, so callers must handle NULL returns. `netcp_align_psdata()` returns padding rather than mutating packet state. Shared lists are protected by the core lock in registration paths, but hook callbacks run in data-path contexts and must be fast and safe.

## Test/Build Signals
Build validates callback signatures and exported symbol declarations against `netcp_core.c` and modules. Runtime signals include successful module registration/attach, hook registration, TX pipe open/close, address/VLAN propagation, hardware timestamp get/set, and RX/TX packet flow through hooks.
