# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_dcbx.h

## Purpose

`qed_dcbx.h` declares QED DCBX state containers, MIB read types, administrative configuration flags, result structures, and local interfaces used by the DCBX implementation and the rest of the QED driver. It is the public/internal contract for allocating DCBX state, processing MIB update events, applying PF update ramrod DCB data, and querying priority-to-TC mappings.

## Important APIs/data structures

- `enum qed_mib_read_type` identifies operational, remote, local, remote LLDP, and local LLDP reads.
- `struct qed_dcbx_app_data` stores negotiated enable/update/priority/TC data and VLAN0 behavior for one protocol.
- `struct qed_dcbx_set` is the admin configuration staging object. Override flags identify which state, PFC, ETS, APP, or DSCP fields should be applied.
- `struct qed_dcbx_results` stores the active negotiated state for all DCBX protocol types and the PF ID.
- `struct qed_dcbx_app_metadata` maps protocol IDs to names and QED personalities.
- `struct qed_dcbx_info` is the per-HW-function DCBX state object containing LLDP data, local admin data, operational/remote MIBs, cached set/get structures, results, and capability bits.
- `struct qed_dcbx_mib_meta_data` describes a MIB copy operation target, source address, and size.
- Exported routines include `qed_dcbx_mib_update_event()`, `qed_dcbx_info_alloc()`, `qed_dcbx_info_free()`, `qed_dcbx_set_pf_update_params()`, and `qed_dcbx_get_priority_tc()`. `CONFIG_DCB` additionally exposes admin get/config functions and `qed_dcbnl_ops_pass`.

## Control flow

The driver allocates `p_hwfn->p_dcbx_info` with `qed_dcbx_info_alloc()` during device setup. MCP events call `qed_dcbx_mib_update_event()` with a MIB type and PTT; the implementation updates the relevant cached MIB/get/results state. Slowpath PF update code calls `qed_dcbx_set_pf_update_params()` to copy negotiated DCB settings into FW ramrod data. Traffic-class users call `qed_dcbx_get_priority_tc()` after operational data is valid. When `CONFIG_DCB` is enabled, dcbnl callbacks stage or commit admin settings through `qed_dcbx_get_config_params()` and `qed_dcbx_config_params()`.

## Dependencies

The header includes kernel types/slab and QED headers for core device state, HSI definitions, hardware access, MCP access, and register addresses. It depends on DCBX and LLDP structures defined by QED firmware HSI headers, Linux DCB-facing QED types such as `struct qed_dcbx_get`, `struct qed_dcbx_admin_params`, and ramrod structures such as `struct pf_update_ramrod_data`.

## Integration points

`struct qed_dcbx_info` is attached to `struct qed_hwfn` and shared between MCP event handling, slowpath PF updates, DCB netlink operations, and protocol callbacks. `qed_dcbnl_ops_pass` is the bridge to Ethernet DCB operations when configured. `qed_dcbx_get_priority_tc()` exposes operational ETS priority-to-TC mapping to other driver subsystems that need to classify traffic by negotiated DCB state.

## Risks

- `DCBX_CONFIG_MAX_APP_PROTOCOL` is four, while result arrays are sized by `DCBX_MAX_PROTOCOL_TYPE`; code that copies app entries must respect the smaller admin/app table limit.
- Override flags drive partial configuration updates; forgetting to set a flag can silently stage a value that is never written.
- `QED_DCBX_VERSION_*` constants are local abstractions and must stay aligned with MFW `DCBX_CONFIG_VERSION_*` handling in the implementation.
- `qed_dcbx_get_priority_tc()` assumes `p_dcbx_info` exists and has valid operational data; callers before DCBX initialization receive default TC only if the implementation reaches its validity checks safely.
- Most configuration APIs are hidden behind `CONFIG_DCB`, so call sites must also be conditional.

## Test/build signals

Compile with `CONFIG_DCB` enabled to validate the admin API prototypes and `qed_dcbnl_ops_pass`, and without it to ensure only local interfaces remain visible. Runtime signals include successful allocation/free, valid MIB update event processing for all `qed_mib_read_type` values, correct PF update ramrod field population, and default/negotiated results from `qed_dcbx_get_priority_tc()`.
