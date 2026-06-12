# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hnae3.h

## Purpose
`hnae3.h` is the central HNS3 hardware abstraction header. It defines the public contract between HNAE3 algorithm/device code, the Ethernet client, RoCE client support, DCBNL support, debugfs readers, and per-queue resources. The file does not implement device behavior directly; it standardizes constants, capability bits, reset/error enums, operation tables, handle layouts, and helper macros used by PF/VF and client-facing code.

## Important APIs/data structures
- `struct hnae3_ae_dev` represents an acceleration engine device, including the `pci_dev`, operations table, capability bitmap, device specs, private data, and primary handle.
- `struct hnae3_ae_ops` is the main hardware operations vtable. It covers lifecycle, link, pause/FEC/RSS/TC, vectors, queues, VLAN, VF, PTP, debugfs, timestamping, WOL, cls_flower, reset, and stats entry points.
- `struct hnae3_client` and `struct hnae3_client_ops` describe upper-layer clients and callbacks for instance lifecycle, link changes, reset notifications, and hardware error processing.
- `struct hnae3_handle` is the shared object handed to clients. It embeds either KNIC or RoCE private information through a union and carries client, PCI, AE algorithm, flags, debugfs, message level, and private feature flags.
- `struct hnae3_knic_private_info` holds netdev-facing queue, RSS, traffic-class, DCB, descriptor, interrupt, and DSCP state.
- `struct hnae3_dcb_ops` exposes IEEE ETS/PFC, DCBX, and `setup_tc` callbacks used by the netdev DCBNL adapter.
- Capability helpers such as `hnae3_dev_fec_supported()`, `hnae3_dev_ptp_supported()`, and `hnae3_ae_dev_tqp_txrx_indep_supported()` wrap bitmap tests over `ae_dev->caps`.
- Field helpers `hnae3_set_field()`, `hnae3_get_field()`, `hnae3_set_bit()`, and `hnae3_get_bit()` are used across command/register code.
- `enum hnae3_dbg_cmd` is the debugfs command namespace consumed by debugfs setup and AE debug reader dispatch.

## Control flow
As a header, control flow is expressed through callback contracts rather than local execution. Device-specific code registers AE algorithms and AE devices with `hnae3_register_ae_algo()` and `hnae3_register_ae_dev()`, while clients register through `hnae3_register_client()`. The core framework then binds clients to AE devices through `hnae3_handle` objects and dispatches netdev or RDMA operations through the operation tables. Feature-specific paths first test capability bits and then invoke optional AE/DCB callbacks when available.

## Dependencies
The header depends on Linux kernel networking, PCI, ethtool, DCBNL, packet scheduler, bitmap, ACPI, and device types. It exposes references to `struct net_device`, `struct pci_dev`, `struct ethtool_*`, `struct ifla_vf_info`, `struct flow_cls_offload`, `struct sk_buff`, `struct kernel_hwtstamp_config`, and `struct netlink_ext_ack` through function pointer signatures.

## Integration points
- `hns3_dcbnl.c` uses `hnae3_handle` and `hnae3_dcb_ops` to attach DCBNL operations to PF netdevs.
- `hns3_debugfs.c` uses `enum hnae3_dbg_cmd`, `hnae3_seq_file_to_ae_dev()`, `hnae3_seq_file_to_handle()`, debugfs dentry storage in `hnae3_handle`, and AE debug callbacks.
- Common command/RSS/TQP code uses capability bits, device versions, queue layouts, and field helpers from this header.
- Device implementations must populate `hnae3_ae_ops`; clients must provide `hnae3_client_ops`; netdev state is mediated through `hnae3_knic_private_info`.

## Risks
- The large operation table is an ABI-like internal contract; mismatched optional callback handling can produce NULL dereferences or silent `-EOPNOTSUPP` behavior.
- Capability bit additions require synchronized updates across firmware parsing, debug reporting, and helper macros.
- The `hnae3_handle` union relies on `netdev` being the first member of both client private structs; layout changes can break callers that treat the handle polymorphically.
- Field macros do not validate input range, so out-of-range values can be truncated silently when programming registers or descriptors.

## Test/build signals
- Build coverage comes from compiling HNS3 PF/VF/common driver objects that include this header.
- Runtime validation is indirect: successful driver probe, client registration, RSS/DCB/debugfs operations, and reset handling exercise the contracts.
- Compile failures after editing this header are high-signal because many files depend on the exact enum names, struct layouts, and operation signatures.
