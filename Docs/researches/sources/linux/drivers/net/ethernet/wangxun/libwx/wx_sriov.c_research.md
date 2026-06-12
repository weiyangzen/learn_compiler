# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_sriov.c

## Purpose
`wx_sriov.c` implements the PF-side SR-IOV control plane shared by Wangxun PF drivers. It enables and disables PCI VFs, allocates PF bookkeeping for each VF, handles VF mailbox requests, programs VF MAC/VLAN/multicast/xcast state, and notifies VFs about reset and link changes.

## important APIs/data structures
The exported PF entry points are `wx_disable_sriov()`, `wx_pci_sriov_configure()`, `wx_msg_task()`, `wx_disable_vf_rx_tx()`, `wx_ping_all_vfs_with_link_status()`, and `wx_set_all_vfs()`. The central state is `struct wx`, especially `num_vfs`, `vfinfo`, `mv_list`, `ring_feature[RING_F_VMDQ]`, flags such as `WX_FLAG_SRIOV_ENABLED`, and mailbox helpers from `wx_mbx.h`. Per-VF state lives in `struct vf_data_storage`; extra MACVLAN filters use `struct vf_macvlans`.

## control flow
SR-IOV enable starts at `wx_pci_sriov_configure()`, which calls `wx_pci_sriov_enable()`, then `__wx_enable_sriov()`, initializes each VF, reinitializes traffic classes through `setup_tc`, and finally calls `pci_enable_sriov()`. Disable follows `wx_pci_sriov_disable()` through `wx_disable_sriov()` and clears hardware/software VF state. Runtime mailbox handling is driven by `wx_msg_task()`, which checks each VF for reset, message, and ack events, then dispatches requests such as reset, MAC, VLAN, multicast, LPE, MACVLAN, API negotiation, queue query, link state, firmware version, and xcast mode.

## Dependencies
This file depends on Linux PCI, netdevice, and ethernet helpers, plus `wx_type.h`, `wx_hw.h`, `wx_mbx.h`, and `wx_sriov.h`. It uses shared register access macros (`rd32`, `wr32`, `wr32m`), filter helpers (`wx_add_mac_filter()`, `wx_del_mac_filter()`, `wx_set_vfta()`), and PF/VF mailbox operations.

## integration points
PF drivers register `wx_pci_sriov_configure()` as their PCI `.sriov_configure` callback. PF interrupt handlers call `wx_msg_task()` when VF mailbox causes are reported. Link paths call `wx_ping_all_vfs_with_link_status()` and reset/open paths call `wx_set_all_vfs()` or `wx_disable_vf_rx_tx()` to synchronize VF reachability.

## Risks
Several operations mutate hardware filters and `vfinfo` state based on mailbox payloads, so bounds and state sequencing are critical. `wx_set_vf_vlan()` contains a duplicate `return 0;` after the zero-VLAN delete check, which makes the later `wx_set_vfta()` unreachable in this source snapshot. `wx_set_vf_macvlan()` also has a duplicated `entry = NULL;`. SR-IOV enable allocates `vfinfo` before `wx_alloc_vf_macvlans()` and returns directly on allocation failure from the latter, so callers rely on later cleanup paths to prevent leaks.

## test/build signals
Successful integration requires PF drivers to build with `CONFIG_NGBE` or `CONFIG_TXGBE` and libwx mailbox/filter symbols available. Runtime signals include `SR-IOV enabled with %d VFs`, mailbox ACK/NACK behavior, `ip link set <pf> vf ...` operations, VF reset replies, and link notifications reaching VF drivers.
