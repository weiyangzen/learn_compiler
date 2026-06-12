# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_sriov.c

## Purpose
`bnxt_sriov.c` implements SR-IOV control for the Broadcom BNXT Ethernet driver. Under `CONFIG_BNXT_SRIOV`, it handles PF-side VF provisioning, VF netdevice operations, hardware resource reservation, VF message forwarding/validation, VF link/MAC policy, and SR-IOV enable/disable sequencing. When SR-IOV support is not compiled in, the file provides small fallback stubs for common callers.

## Important APIs and Data Structures
- Public PF/VF control entry points include `bnxt_sriov_configure()`, `bnxt_cfg_hw_sriov()`, `__bnxt_sriov_disable()`, `bnxt_get_vf_config()`, `bnxt_set_vf_mac()`, `bnxt_set_vf_vlan()`, `bnxt_set_vf_bw()`, `bnxt_set_vf_link_state()`, `bnxt_set_vf_spoofchk()`, and `bnxt_set_vf_trust()`.
- VF request handling is exposed through `bnxt_hwrm_exec_fwd_req()`, `bnxt_approve_mac()`, and `bnxt_update_vf_mac()`.
- The file primarily manipulates `struct bnxt`, `struct bnxt_pf_info`, and per-VF `struct bnxt_vf_info` state, including `fw_fid`, configured/admin MACs, VLAN, rates, trust/spoof/link flags, DMA-backed forwarded HWRM request buffers, and `vf_event_bmap`.
- Hardware control is issued through HWRM request structs such as `hwrm_func_cfg_input`, `hwrm_func_vf_resource_cfg_input`, `hwrm_func_buf_rgtr_input`, `hwrm_fwd_resp_input`, `hwrm_reject_fwd_resp_input`, `hwrm_exec_fwd_resp_input`, and `hwrm_fwd_async_event_cmpl_input`.

## Control Flow
- VF netdevice operations first pass through `bnxt_vf_ndo_prep()` to reject calls when SR-IOV is inactive or the VF id is out of range.
- `bnxt_sriov_configure()` is the PCI SR-IOV configure hook. It rejects requests when the PF netdev is down or firmware reset is active, blocks reconfiguration while VFs are assigned, disables any previous VFs, then calls `bnxt_sriov_enable()` for nonzero requests.
- `bnxt_sriov_enable()` reduces the requested VF count until minimum PF-free RX/TX/RSS/CP/stat resources can cover the VFs, allocates per-VF software/DMA buffers, configures hardware with `bnxt_cfg_hw_sriov()`, enables PCI SR-IOV, and creates VF representors when the e-switch is already in switchdev mode.
- `bnxt_cfg_hw_sriov()` registers VF forwarded-request buffers, reserves VF resources through either new resource-manager `bnxt_hwrm_func_vf_resc_cfg()` or legacy `bnxt_hwrm_func_cfg()`, and optionally divides RoCE VF resources.
- `__bnxt_sriov_disable()` destroys representors under the devlink lock, either forwards a PF unload event when VFs are assigned or disables PCI SR-IOV and frees VF hardware resources, then frees per-VF software state.
- `bnxt_hwrm_exec_fwd_req()` scans `vf_event_bmap`; each pending VF request is interpreted by HWRM request type and either forwarded, rejected, or answered with synthetic link state.

## Dependencies
- The file depends on BNXT core structures and helpers from `bnxt.h`, HWRM request helpers from `bnxt_hwrm.h`, SR-IOV declarations in `bnxt_sriov.h`, representor lifecycle in `bnxt_vfr.h`, and speed conversion from `bnxt_ethtool.h`.
- It uses Linux PCI SR-IOV APIs (`pci_enable_sriov()`, `pci_disable_sriov()`, `pci_num_vf()`, `pci_vfs_assigned()`), netdevice locking, VLAN/MAC validation helpers, DMA coherent allocation, bitmaps, and DCB/netdevice user-facing VF configuration types.
- Many paths are firmware capability gated by fields such as `hwrm_spec_code`, `fw_cap`, `BNXT_NEW_RM()`, `BNXT_RDMA_SRIOV_EN()`, and chip-generation flags.

## Integration Points
- PF netdevice VF ndo callbacks use this file to enforce admin MAC, VLAN, trust, spoof-check, bandwidth, and link state.
- The PCI SR-IOV configure callback enters through `bnxt_sriov_configure()`.
- VF representor creation/destruction integrates with `bnxt_vfr.c` when switchdev mode is active.
- RDMA/RoCE resource division is coordinated through BNXT RoCE capability macros and HWRM function configuration.
- VF-side MAC handling integrates with firmware forwarded requests: a VF asks the PF to approve MAC changes with `HWRM_FUNC_VF_CFG`, and the PF may execute or reject the encapsulated request.

## Risks
- Resource accounting is sensitive: partial VF resource reservation updates `pf->active_vfs` and decrements global hardware resource maxima, so error unwinding must stay aligned with firmware state.
- `bnxt_alloc_vf_resources()` can fail after allocating DMA pages or the VF array; callers rely on `bnxt_free_vf_resources()` to clean all partial allocations.
- VF trust and MAC validation are policy-critical. Misinterpreting zero/admin/VF MAC state can either block legitimate VF changes or allow spoofing.
- Link-state emulation for forced VF link uses cached PF PHY data and synthetic responses, which must match the HWRM ABI size assumptions in `bnxt_sriov.h`.
- Reconfiguration is serialized through rtnl/netdev/devlink locks and `sriov_cfg_wait`; changes around locking can race with representor lifecycle or FW reset handling.

## Test and Build Signals
- Build coverage depends on both `CONFIG_BNXT_SRIOV=y` and the non-SR-IOV fallback branch.
- Useful compile signals include type checking for all HWRM request layouts and size macros used for forwarded responses.
- Runtime signals are SR-IOV enable/disable through sysfs, `ip link set dev <pf> vf ...` operations for MAC/VLAN/rate/trust/spoof/link, VF MAC changes from the VF driver, PCI assigned-VF refusal paths, and switchdev mode with representor creation.
- Firmware reset or PF close/open scenarios should exercise cleanup paths, resource reclamation, and representor interaction.
