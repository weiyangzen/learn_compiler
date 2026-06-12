# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_dcbx.c

## Purpose

`qed_dcbx.c` implements Data Center Bridging Exchange support for QED. It reads local, remote, operational, and LLDP MIBs from MCP public memory, parses APP/ETS/PFC information, updates driver protocol DCB results, reconfigures hardware/FW on operational changes, exposes helper data for PF update ramrods, and, under `CONFIG_DCB`, implements the dcbnl operations table.

## Important APIs/data structures

- `qed_dcbx_app_update[]` maps DCBX protocol IDs to names and QED PCI personalities for iSCSI, FCoE, RoCE, RoCEv2, and Ethernet.
- TLV classifiers such as `qed_dcbx_fcoe_tlv()`, `qed_dcbx_roce_tlv()`, `qed_dcbx_roce_v2_tlv()`, `qed_dcbx_iscsi_tlv()`, and `qed_dcbx_default_tlv()` identify APP entries from MFW bitfields.
- `qed_dcbx_process_tlv()` and `qed_dcbx_process_mib_info()` convert operational MIB data into `struct qed_dcbx_results` and update `hw_info.num_active_tc` plus `qm_info.ooo_tc`.
- MIB access helpers include `qed_dcbx_copy_mib()`, the per-MIB read functions, and `qed_dcbx_read_mib()`.
- `qed_dcbx_mib_update_event()` is the main event entry point for MIB changes.
- `qed_dcbx_set_pf_update_params()` translates stored DCB results into `struct pf_update_ramrod_data`.
- `qed_dcbx_get_priority_tc()` returns the negotiated TC for a priority.
- Under `CONFIG_DCB`, `qed_dcbx_get_config_params()` and `qed_dcbx_config_params()` manage staged/admin DCBX configuration, while `qed_dcbnl_ops_pass` exposes netlink callbacks.

## Control flow

For a MIB update, `qed_dcbx_mib_update_event()` reads the requested MIB from MCP memory. Operational MIB updates are parsed by `qed_dcbx_process_mib_info()`, which extracts version, APP table, ETS priority-to-TC map, active TCs, and out-of-order TC. It then calls `qed_dcbx_process_tlv()` to identify protocol TLVs, fill per-protocol priority/TC/enable/update data, apply default protocol behavior for missing TLVs, and adjust offload TC for matching personalities.

After successful operational parsing, the driver reconfigures QM with `qed_qm_reconf()`, sends `qed_sp_pf_update()`, and updates RoCE DPM behavior when appropriate. It refreshes cached get-parameters, programs NIG EDPM TC enable bits for RoCE/RoCEv2, and sends an asynchronous DCBX notification through protocol callbacks.

Configuration under `CONFIG_DCB` reads current operational data into a cached `qed_dcbx_set` object, applies dcbnl changes to override flags and parameter fields, stages changes when `hw_commit` is false, and writes local admin DCBX MIB plus sends `DRV_MSG_CODE_SET_DCBX` when committed.

## Dependencies

The file includes kernel byteorder, bitops, DCB netlink, errno, slab, string helpers, and QED headers for contexts, DCBX declarations, HSI/MFW structures, slowpath, SR-IOV, and RDMA. It depends on MCP public-memory layouts (`struct public_port`, `dcbx_mib`, `dcbx_local_params`, LLDP structures), QED register access (`qed_memcpy_from()`, `qed_memcpy_to()`, `qed_wr()`), PTT acquisition, MCP mailbox commands, slowpath PF update, QM reconfiguration, and RDMA DPM adjustment.

## Integration points

DCBX results are stored in `p_hwfn->p_dcbx_info` and consumed by PF update ramrods, QM configuration, RDMA DPM, NIG EDPM TC programming, and protocol callbacks. The `qed_dcbnl_ops_pass` table connects this code to Linux DCB netlink operations when `CONFIG_DCB` is enabled. The code also uses `qed_cxt.h` for `qed_qm_reconf()` and interacts with `hw_info` personality/TC fields so negotiated DCBX state influences offload queue mapping.

## Risks

- MIB consistency depends on matching prefix/suffix sequence numbers within `QED_DCBX_MAX_MIB_READ_TRY`; persistent mismatch returns `-EIO`.
- APP TLV priority parsing uses `ffs(priority_map) - 1`; empty priority maps are rejected, but multi-bit maps are reduced to the first set priority.
- IEEE APP set/get paths store priority as a bit map in some paths and convert with `ffs()` in others, so callers must supply fields in the expected representation.
- Many dcbnl setters stage changes with `hw_commit` false; actual hardware commit occurs through `setall`.
- RoCE-specific DORQ/NIG programming is tied to negotiated DCBX data and UFP flags; incorrect TLV classification can alter offload TC and EDPM behavior.
- `CONFIG_DCB` gates most administrative APIs, so builds without it retain event parsing but not netlink configuration entry points.

## Test/build signals

Build signals should include both `CONFIG_DCB=y` and disabled configurations. Runtime tests should cover operational, local, remote, local LLDP, and remote LLDP MIB reads; successful sequence-number validation; APP TLVs for Ethernet, FCoE, iSCSI, RoCE, and RoCEv2 in IEEE and non-IEEE encodings; QM reconfiguration after operational updates; PF update ramrod data correctness; and dcbnl get/set/setall flows. Error-path tests should include invalid priorities, unsupported selectors, full APP tables, missing PTT, VF rejection, and MIB sequence mismatches.
