# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_vfr.c

## Purpose
`bnxt_vfr.c` implements SR-IOV VF representor support for BNXT switchdev mode under `CONFIG_BNXT_SRIOV`. It creates per-VF representor netdevices, maps firmware CFA codes to representors, muxes representor TX through the PF, receives representor RX packets, wires TC flower offload for representors, and exposes devlink e-switch mode get/set helpers.

## Important APIs and Data Structures
- Public representor APIs are `bnxt_vf_reps_create()`, `bnxt_vf_reps_destroy()`, `bnxt_vf_reps_close()`, `bnxt_vf_reps_open()`, `bnxt_vf_rep_rx()`, `bnxt_get_vf_rep()`, `bnxt_vf_reps_alloc()`, `bnxt_vf_reps_free()`, and `bnxt_dev_is_vf_rep()`.
- Devlink APIs are `bnxt_dl_eswitch_mode_get()` and `bnxt_dl_eswitch_mode_set()`.
- Firmware CFA object helpers are `hwrm_cfa_vfr_alloc()`, `hwrm_cfa_vfr_free()`, and `bnxt_hwrm_vfr_qcfg()`.
- Per-representor state is stored in `struct bnxt_vf_rep` behind `netdev_priv()`, including `bp`, `dev`, `vf_idx`, `tx_cfa_action`, `rx_cfa_code`, `dst`, and software RX/TX stats.
- `bp->cfa_code_map` is a `MAX_CFA_CODE` array mapping RX CFA code to VF index; `bp->vf_reps[]` stores representor pointers.

## Control Flow
- `bnxt_dl_eswitch_mode_set()` switches between legacy and switchdev. Legacy destroys representors; switchdev checks firmware support and creates representors for existing VFs.
- `bnxt_vf_reps_create()` allocates `bp->vf_reps`, builds a CFA-code map, allocates each representor netdev, allocates firmware VFR CFA handles, initializes netdev features/MAC/MTU, registers the netdev, then publishes the CFA-code map only after all representors are ready.
- `bnxt_alloc_vf_rep()` allocates firmware VFR resources, stores the RX CFA code mapping, creates a `metadata_dst`, and stores TX CFA action as a hardware port mux id pointing to the PF lower device.
- Representor TX (`bnxt_vf_rep_xmit()`) replaces the skb destination metadata with the representor's metadata destination and queues the skb on the PF lower device; RX (`bnxt_vf_rep_rx()`) updates stats and injects the skb into the stack.
- Destroy path quiesces the PF if running, unpublishes the CFA map before netdev unregistration, frees firmware VFR handles and metadata destinations, then unregisters/frees representor netdevs.
- Hot-reset helper paths `bnxt_vf_reps_free()` and `bnxt_vf_reps_alloc()` free/reallocate firmware VFR resources while keeping netdevices active.

## Dependencies
- Depends on SR-IOV being compiled in, PCI VF count, BNXT HWRM helpers, BNXT devlink helpers, BNXT TC flower support checks, metadata destination support, netdevice registration, ethtool ops, and port parent id APIs.
- Firmware support is checked through HWRM spec code for switchdev mode and CFA VFR HWRM commands.
- TC setup on representors depends on `bnxt_tc_flower_enabled()` and `bnxt_tc_setup_flower()`.

## Integration Points
- `bnxt_sriov.c` creates/destroys representors when SR-IOV is enabled/disabled in switchdev mode.
- RX path can call `bnxt_get_vf_rep()` to translate a packet CFA code into a representor netdev.
- TC offload rules installed on a representor use the represented VF firmware FID as the source FID for `bnxt_tc_setup_flower()`.
- Devlink e-switch mode operations use this file to transition between legacy and switchdev behavior.

## Risks
- The CFA-code map is intentionally published only after successful full initialization and removed before PF reopen during destroy; changing that ordering can expose partially initialized representors to RX.
- Representor destroy takes care to avoid unregistering netdevs under the netdev instance lock; locking changes can deadlock with `unregister_netdev()`.
- Hot reset paths free firmware handles while netdevices stay registered, so TX/open paths must handle invalid CFA handles.
- `MAX_CFA_CODE` is large and fully initialized; allocation failure or partial initialization must unwind all representors and firmware objects.
- Representor TX relies on metadata destination lower device and port id semantics matching PF transmit handling.

## Test and Build Signals
- Build with `CONFIG_BNXT_SRIOV`; the header stubs cover non-SR-IOV builds.
- Runtime checks include devlink e-switch legacy/switchdev transitions, enabling SR-IOV before/after switchdev mode, representor netdev registration, representor open/close with PF open/close, TC flower offload on representors, RX CFA-code demux, and firmware hot reset VFR reallocation.
- Negative tests should cover missing DSN, unsupported HWRM spec, register_netdev failure unwind, and switchdev mode with zero VFs.
