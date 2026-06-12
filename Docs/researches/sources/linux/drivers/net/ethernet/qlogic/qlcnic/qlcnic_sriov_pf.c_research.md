# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic_sriov_pf.c

## Purpose
This file implements PF-only SR-IOV management for qlcnic. It enables and disables PCI SR-IOV, configures PF vports, eswitch and VLAN filtering, partitions resources across PF and VFs, validates and proxies VF mailbox commands, handles hardware and software FLR, and backs the netdev VF administration callbacks for MAC, VLAN, bandwidth, spoof-check, and VF config reporting.

## Important APIs and Data Structures
- `qlcnic_pci_sriov_configure()` is the PCI SR-IOV configure callback wrapper; it serializes against reset and dispatches enable or disable.
- `__qlcnic_pci_sriov_enable()`, `qlcnic_pci_sriov_enable()`, `qlcnic_pci_sriov_disable()`, `qlcnic_sriov_pf_enable()`, `qlcnic_sriov_pf_disable()`, and `qlcnic_sriov_pf_cleanup()` implement the PF lifecycle.
- `qlcnic_sriov_pf_init()` configures VLAN filtering, optional VF flood, eswitch, PF vport, PF resource discovery, PF resource limits, and back-channel interrupts.
- `qlcnic_sriov_pf_process_bc_cmd()` dispatches VF back-channel commands either to private BC handlers, validated firmware command handlers, or a small passthrough list.
- Handler tables `qlcnic_pf_bc_cmd_hdlr[]`, `qlcnic_pf_fw_cmd_hdlr[]`, and `qlcnic_pf_passthru_supp_cmds[]` define the VF command surface.
- Netdev administration APIs include `qlcnic_sriov_set_vf_mac()`, `qlcnic_sriov_set_vf_tx_rate()`, `qlcnic_sriov_set_vf_vlan()`, `qlcnic_sriov_get_vf_config()`, and `qlcnic_sriov_set_vf_spoofchk()`.

## Control Flow
Enabling SR-IOV requires MSI-X, stops the running netdev under RTNL, sets SR-IOV state and PF op mode, allocates shared SR-IOV state, creates the FLR queue, initializes PF firmware state, allocates VLAN lists, restarts the netdev, and finally calls `pci_enable_sriov()`. Disabling refuses if VFs are assigned, disables PCI SR-IOV, stops the interface, frees VLANs, tears down PF firmware state, reconfigures default op mode, and restarts the interface. VF channel init creates a VF vport and applies resource/ACL settings; channel termination clears guest VLANs and disables the VF vport. VF mailbox commands are accepted only after per-command validation injects the VF vport handle, context id, interrupt function id, VLAN mode, or MTU bounds required by firmware.

## Dependencies
The file depends on `qlcnic_sriov.h` and `qlcnic.h`, plus PCI SR-IOV services, netdev RTNL state transitions, qlcnic mailbox commands, qlcnic NIC/vport information structures, and Linux workqueues. It also depends on common SR-IOV helpers for VF indexing, VLAN list management, active transaction list insertion, and cleanup.

## Integration Points
The common back-channel file calls `qlcnic_sriov_pf_process_bc_cmd()` for PF-side VF command handling and `qlcnic_sriov_pf_handle_flr()` for FLR events. Core qlcnic mailbox-building code can call the `qlcnic_pf_set_interface_id_*()` helpers to insert PF vport ids into PF-originated commands. Netdev VF configuration callbacks route through the exported SR-IOV setters and getter.

## Risks
PF code is policy and security critical because it validates untrusted VF mailbox requests before forwarding them to firmware. Missing validation could let a VF address another function's context, interrupt, MAC/VLAN filter, or vport. SR-IOV enable and disable have many rollback stages, so cleanup ordering must stay aligned with allocation order. VF MAC, VLAN, and spoof-check changes are rejected while the VF driver is loaded; callers must handle `-EOPNOTSUPP`. FLR handling must safely cancel transaction work, delete contexts, disable vports, and possibly resume a saved software-FLR transaction.

## Test and Build Signals
Build signals include compilation with `CONFIG_QLCNIC_SRIOV` and matching netdev VF callback signatures. Runtime validation should cover enabling a nonzero VF count, disabling with no assigned VFs, refusal while VFs are assigned, VF channel init/term, VF RX/TX context create/destroy, guest VLAN add/delete in both 83xx and 84xx behavior, FLR and software-FLR recovery, and `ip link set dev PF vf N ...` operations for MAC, VLAN, spoof-check, and rates.
