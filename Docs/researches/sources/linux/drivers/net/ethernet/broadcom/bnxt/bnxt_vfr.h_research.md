# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_vfr.h

## Purpose
`bnxt_vfr.h` declares the BNXT VF representor interface and provides inline stubs when SR-IOV support is disabled. It is the local contract between SR-IOV setup, RX demux, devlink e-switch mode handling, and TC representor offload.

## Important APIs and Data Structures
- `MAX_CFA_CODE` defines the representor RX CFA-code mapping space when SR-IOV is enabled.
- Declared APIs cover representor creation/destruction, PF open/close propagation, RX delivery, CFA-code lookup, hot-reset allocation/free, representor detection, and devlink e-switch mode get/set.
- `bnxt_vf_rep_get_fid()` is an inline helper that maps a representor netdev to the represented VF firmware FID through `vf_rep->bp->pf.vf[vf_rep->vf_idx].fw_fid`.
- The disabled branch provides no-op or neutral inline functions for most representor operations.

## Control Flow
- SR-IOV and devlink paths call `bnxt_vf_reps_create()` and `bnxt_vf_reps_destroy()` around switchdev-mode lifetime.
- PF open/close paths can call `bnxt_vf_reps_open()` and `bnxt_vf_reps_close()` to mirror carrier/queue state into representors.
- RX path can call `bnxt_get_vf_rep()` and then `bnxt_vf_rep_rx()` to deliver packets to a representor netdev.
- TC code and representor setup use `bnxt_dev_is_vf_rep()` and `bnxt_vf_rep_get_fid()` to recognize representor targets and translate them to FIDs.

## Dependencies
- Enabled declarations require BNXT core types including `struct bnxt` and `struct bnxt_vf_rep`, Linux `struct net_device`, `struct sk_buff`, `struct devlink`, and `struct netlink_ext_ack`.
- Stubs require only enough type visibility for pointer declarations.
- The header is gated by `CONFIG_BNXT_SRIOV`, not by a separate switchdev option.

## Integration Points
- Included by `bnxt_vfr.c` for implementations, `bnxt_sriov.c` for representor lifecycle during SR-IOV enable/disable, and `bnxt_tc.c` for destination representor/FID handling.
- Devlink mode APIs declared here are used by BNXT devlink registration code outside this subset.
- The inline FID helper is critical for TC rules installed on VF representor netdevices.

## Risks
- In non-SR-IOV builds, there are no stubs for `bnxt_dl_eswitch_mode_get()` and `bnxt_dl_eswitch_mode_set()` in this header; callers must be gated appropriately elsewhere.
- `bnxt_vf_rep_get_fid()` assumes the passed netdev is a valid BNXT VF representor and that VF state is initialized.
- `MAX_CFA_CODE` must match the representor implementation's CFA-code map allocation and lookup range.

## Test and Build Signals
- Build both `CONFIG_BNXT_SRIOV=y` and disabled configurations to verify declarations/stubs match callers.
- Runtime behavior is covered through switchdev representor creation, RX CFA-code lookup, TC forwarding to representors, and hot-reset reallocation.
