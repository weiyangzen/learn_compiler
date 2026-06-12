# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_sriov.c

## Purpose
`hinic_sriov.c` implements PF/VF SR-IOV support for HiNIC. It handles VF registration and mailbox routing, PF-controlled VF MAC/VLAN/rate/trust/spoof/link policy, VF capability replies, link notifications to VFs, VF hardware initialization/deinitialization, and PCI SR-IOV enable/disable operations.

## Important APIs/Data Structures
Public netdev operations include `hinic_ndo_set_vf_mac`, `hinic_ndo_set_vf_vlan`, `hinic_ndo_get_vf_config`, `hinic_ndo_set_vf_trust`, `hinic_ndo_set_vf_bw`, `hinic_ndo_set_vf_spoofchk`, and `hinic_ndo_set_vf_link_state`. Driver lifecycle APIs include `hinic_notify_all_vfs_link_changed`, `hinic_vf_func_init`, `hinic_vf_func_free`, `hinic_pci_sriov_disable`, and `hinic_pci_sriov_configure`. Key state is stored in `struct vf_data_storage` arrays inside `func_to_io` and `struct hinic_sriov_info` inside `hinic_dev`.

## Control Flow
PF initialization registers mailbox callbacks for configuration and L2NIC messages, allocates VF info storage, and applies the module default link policy. VF initialization sends a register mailbox to the PF. VF registration on the PF replays saved MAC, VLAN, and rate policy. PF mailbox handling first validates allowed commands and function IDs, then handles selected commands locally or forwards them to management firmware. Enabling SR-IOV initializes VF WQ page sizes then calls `pci_enable_sriov`; disabling checks for assigned VFs, disables PCI SR-IOV, resets VF state, and restores WQ page size.

## Dependencies
The file depends on Linux PCI, VLAN, interrupt, ethernet, netdevice, and module APIs, plus HiNIC hardware device, mailbox, command queue, port, device-private, and SR-IOV headers.

## Integration Points
`hinic_main.c` installs the PF netdev VF operations and calls SR-IOV disable during removal. Port commands implement the firmware side of MAC/VLAN/rate/spoof/link operations. Mailbox code calls `nic_pf_mbox_handler` for VF requests.

## Risks
The OS VF ID and hardware VF ID differ by one; every path must use the conversion macros consistently. VF policy is split between firmware state and cached `vf_infos`, so failed rollback can leave stale policy. Disabling SR-IOV while VFs are assigned returns `-EPERM` and leaves hardware available. Some firmware capabilities are optional, especially min rate and spoof check. Trust state changes whether a VF can override a PF-set MAC.

## Test/Build Signals
Signals include PF build with SR-IOV ops, VF register/unregister mailbox success, `ip link set vf` MAC/VLAN/rate/spoof/trust/link operations, VF driver reload policy replay, link notifications, SR-IOV enable/disable, assigned-VF disable refusal, and cleanup on PF remove.
