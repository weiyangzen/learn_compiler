# Research: sources/linux/drivers/net/vmxnet3/vmxnet3_xdp.h

## Purpose
`vmxnet3_xdp.h` is the internal XDP interface for vmxnet3. It defines vmxnet3-specific XDP buffer geometry limits, declares XDP entry points used by the core driver, and provides a small helper to test whether an XDP program is attached.

## Important APIs/Data Structures
- `VMXNET3_XDP_HEADROOM`, `VMXNET3_XDP_RX_TAILROOM`, and `VMXNET3_XDP_RX_OFFSET` define where packet data lives inside a page-pool page.
- `VMXNET3_XDP_MAX_FRSIZE` and `VMXNET3_XDP_MAX_MTU` derive the largest safe single-page XDP frame and MTU after Ethernet, VLAN, and FCS overhead.
- `vmxnet3_xdp()` is declared for `.ndo_bpf`.
- `vmxnet3_xdp_xmit()` is declared for `.ndo_xdp_xmit`.
- `vmxnet3_process_xdp()` and `vmxnet3_process_xdp_small()` are declared for RX completion paths.
- `vmxnet3_pp_get_buff()` is declared for page-pool allocation shared with the core RX path.
- `vmxnet3_xdp_enabled()` reads `adapter->xdp_bpf_prog` with RCU access semantics.

## Control Flow
The header has no standalone runtime flow beyond `vmxnet3_xdp_enabled()`. Its constants feed XDP attach validation, page-pool parameters, RX buffer offsets, and MTU checks in `vmxnet3_drv.c` and `vmxnet3_xdp.c`.

## Dependencies
- Linux filter, BPF trace, netlink, XDP, and page-pool related types through included headers.
- `vmxnet3_int.h` for `struct vmxnet3_adapter`, queue types, descriptor types, and `xdp_bpf_prog`.

## Integration Points
- Included by the core driver to install XDP netdev ops, size page-pool buffers, test XDP state, and call XDP receive helpers.
- Included by `vmxnet3_ethtool.c` to prevent LRO from being enabled while XDP is active.
- Included by `vmxnet3_xdp.c` as its local public interface.

## Risks
- The XDP MTU calculation assumes single-page XDP buffers; changing headroom, tailroom, or offset constants affects attach validation and RX buffer layout.
- `vmxnet3_xdp_enabled()` is a lightweight RCU pointer check, not a full synchronization point; callers must still obey the surrounding RCU/lifecycle rules.
- Prototype changes must be reflected in both the core driver and XDP implementation.

## Test/Build Signals
- Compile signals catch mismatched prototypes across `vmxnet3_drv.c`, `vmxnet3_ethtool.c`, and `vmxnet3_xdp.c`.
- Runtime signals include successful XDP attach/detach, MTU rejection above the computed max, and correct RX behavior with and without an attached program.
