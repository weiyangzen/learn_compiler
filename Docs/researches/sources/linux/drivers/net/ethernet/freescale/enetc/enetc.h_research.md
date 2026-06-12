# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc.h

## Purpose
This header defines the shared ENETC driver data model and common function prototypes. It is the boundary between common ENETC core code, PF/VF-specific drivers, ethtool, control-buffer-descriptor code, QoS code, and ENETC4 support.

## Important APIs/data structures
Important constants include maximum MTU/frame size, CBD alignment, MAC hash table size, RX/TX default ring sizes, descriptor count helpers, ENETC revisions, errata flags, SI feature flags, interrupt coalescing modes, and active offload bits.

Core structures include `struct enetc_mac_filter`, `struct enetc_tx_swbd`, `struct enetc_rx_swbd`, `struct enetc_lso_t`, `struct enetc_ring_stats`, `struct enetc_xdp_data`, `struct enetc_bdr_resource`, `struct enetc_bdr`, `struct enetc_cbdr`, `struct enetc_si`, `struct enetc_int_vector`, `struct enetc_cls_rule`, `struct psfp_cap`, and `struct enetc_ndev_priv`. `struct enetc_drvdata` and `struct enetc_platform_info` encode revision/device-specific behavior. `struct enetc_si_ops` abstracts RSS table operations.

Function prototypes cover port MAC register access, PCI probe/remove, MSI-X allocation, SI capability/configuration/resource handling, netdev open/close/start/stop/xmit/stats/features/ioctl, mqprio, BPF/XDP, hardware timestamping, ethtool ops, CBDR operations, MAC filter entries, RSS tables, and optional QoS/PSFP support.

## Control flow
Inline helpers implement ring index wrapping, descriptor unused counts, RX descriptor addressing with optional extension descriptors, SI private-area lookup, PF detection, PF devfn-to-port mapping, pseudo-MAC detection, CBD data-memory allocation/free, PTP clock availability, and optional QoS enable/disable behavior. The rest of the control flow is implemented by source files such as `enetc.c`.

## Dependencies
The header includes Linux timer, PCI, netdevice, ethernet, DMA, skb, ethtool, NTMP, VLAN, phylink, DIM, and XDP headers. It also includes `enetc_hw.h` and `enetc4_hw.h` for hardware register and descriptor definitions.

## Integration points
PF/VF-specific implementation files use `struct enetc_si` as PCI device private data and `struct enetc_ndev_priv` as netdev private state. `enetc.c` consumes nearly every structure here. `enetc4_debugfs.c` uses `struct enetc_si` and ENETC4 register macros to display MAC filter state.

## Risks
This header encodes cross-module contracts, so changing structure layout or semantics can affect multiple object files. Ring count arrays are fixed at 16 in `enetc_ndev_priv`, while MSI-X vector support is fixed by `ENETC_MAX_BDR_INT`; callers must keep hardware-discovered ring counts within those assumptions. Optional QoS macros compile to stubs when `CONFIG_FSL_ENETC_QOS` is off, which changes feature behavior without changing call sites.

## Test/build signals
Build coverage must include PF, VF, ENETC4, debugfs, PTP, QoS-enabled, and QoS-disabled configurations. Runtime signals include successful use of exported prototypes from PF/VF modules, XDP RX queue registration, CBDR memory allocation, RSS operations through `enetc_si_ops`, and PSFP enable/disable when QoS is configured.
