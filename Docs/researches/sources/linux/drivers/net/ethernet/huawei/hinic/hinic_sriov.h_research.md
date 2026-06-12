# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_sriov.h

## Purpose
`hinic_sriov.h` declares the SR-IOV state, VF policy storage, mailbox payloads, ID conversion macros, and public PF/VF helper APIs used by the HiNIC driver.

## Important APIs/Data Structures
`OS_VF_ID_TO_HW` and `HW_VF_ID_TO_OS` define the one-based hardware VF numbering convention. `enum hinic_sriov_state` tracks enable, disable, and removal state bits. `struct hinic_sriov_info` stores the owning PCI device, hardware device, enabled flag, VF count, and state bitset. `struct vf_data_storage` caches PF-enforced VF MAC, registration state, VLAN/QoS, rates, forced link state, spoof check, and trust state. Mailbox payloads include `struct hinic_register_vf`, `struct hinic_port_mac_update`, and `struct hinic_vf_vlan_config`.

## Control Flow
The header defines the lifecycle exposed to other files: initialize/free VF function behavior during hardware setup, configure PCI SR-IOV from the PCI driver callback, disable SR-IOV during removal, notify VFs of link changes, and handle netdev VF configuration operations.

## Dependencies
It includes `hinic_hw_dev.h`, which provides `struct hinic_hwdev` and related hardware context. It also relies on Linux netdevice and PCI declarations through included headers and prototypes.

## Integration Points
`hinic_main.c` includes this header to install PF-only netdev operations and call `hinic_pci_sriov_configure`. `hinic_sriov.c` implements the declared API. Port and mailbox layers use the payload structures for firmware and PF/VF communication.

## Risks
The ID conversion macros are simple arithmetic and do not validate bounds; callers must check `vf < num_vfs` before converting. `struct vf_data_storage` is the shared policy cache for many operations, so inconsistent indexing can affect the wrong VF. The public API also exposes operations that only make sense for PF devices.

## Test/Build Signals
Build signals include successful compilation of main and SR-IOV source against these declarations. Runtime signals include correct VF numbering in `ip link`, successful VF mailbox registration, link change propagation, policy replay, and SR-IOV enable/disable state transitions.
