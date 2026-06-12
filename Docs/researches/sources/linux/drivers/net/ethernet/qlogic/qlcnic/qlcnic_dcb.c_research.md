# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic_dcb.c

## Purpose

This file implements Data Center Bridging support for qlcnic when DCB is enabled. It registers a per-adapter DCB object, queries firmware DCB capabilities and CEE parameters for 82xx and 83xx devices, maps firmware bitfields into local traffic-class/PFC/app models, handles DCB asynchronous events, and exposes read-only DCB state through `dcbnl_rtnl_ops`.

## Important APIs/Data Structures

- `qlcnic_register_dcb()` allocates `struct qlcnic_dcb`, skips SR-IOV VFs, attaches it to the adapter, and selects 82xx or 83xx DCB ops.
- `struct qlcnic_dcb_capability`, `struct qlcnic_dcb_param`, `struct qlcnic_dcb_mbx_params`, `struct qlcnic_dcb_tc_cfg`, `struct qlcnic_dcb_pg_cfg`, `struct qlcnic_dcb_app`, `struct qlcnic_dcb_cee`, and `struct qlcnic_dcb_cfg` are the internal normalized DCB model.
- `qlcnic_82xx_dcb_ops` and `qlcnic_83xx_dcb_ops` share attach/free/info/dcbnl initialization but differ in hardware capability and CEE parameter query formats.
- `__qlcnic_dcb_attach()` creates the DCB workqueue and allocates config/parameter storage; `__qlcnic_dcb_free()` drains AEN mode, cancels work, destroys the workqueue, and frees state.
- `qlcnic_dcbnl_ops` exposes state, permanent MAC, TX PG/PFC config, capability, number of TCs, app lookup, PFC state, DCBX mode, feature config, peer app info/table, and CEE peer PG/PFC.

## Control Flow

- Registration only allocates the DCB shell. Later `qlcnic_dcb_enable()` calls `attach`, which creates workqueue/storage, and `qlcnic_dcb_get_info()` queries hardware capability plus CEE config.
- Capability query uses `QLCNIC_CMD_DCB_QUERY_CAP`; common parsing validates max TC, ETS TC, and PFC TC limits, then 82xx marks CEE/LLD-managed capability while 83xx can mark CEE and IEEE capability bits. DCB state is set only when DCB, TSA, and ETS are supported.
- 82xx CEE parameter query allocates DMA response memory for local, operational, and peer parameter IDs, submits `QLCNIC_CMD_DCB_QUERY_PARAM`, endian-converts the firmware layout, and fills `dcb->param`.
- 83xx CEE parameter query uses mailbox response words directly with a firmware-version bit in request arg0, reconstructing `prio_tc_map` and all local/oper/peer parameter blocks from response slots.
- Mapping runs for local, operational, and peer data. It clears stale config, marks PFC and TC validity from firmware headers/capability, fills traffic-class mappings, priority-group bandwidth/TSA, app selectors/protocols/priorities, updates kernel DCB app entries for operational apps, and notifies DCBNL.
- AEN handlers set `QLCNIC_DCB_AEN_MODE`, optionally update 83xx DCB state from the event word, and queue delayed work to re-query CEE config.

## Dependencies

- Includes `<linux/types.h>` and `qlcnic.h`.
- Depends on `CONFIG_QLCNIC_DCB` for compilation through the header wrapper, kernel DCBNL APIs, DCB capability constants, `dcb_setapp()`, `dcb_getapp()`, and `dcbnl_cee_notify()`.
- Uses qlcnic mailbox helpers `qlcnic_alloc_mbx_args()`, `qlcnic_issue_cmd()`, and `qlcnic_free_mbx_args()`, plus DMA coherent allocation for the 82xx parameter response.
- Uses adapter type helpers such as `qlcnic_82xx_check()`, `qlcnic_83xx_check()`, and `qlcnic_sriov_vf_check()`.

## Integration Points

- 83xx initialization enables and refreshes DCB through `qlcnic_dcb_enable()` and `qlcnic_dcb_get_info()`.
- DCB asynchronous event delivery enters through the inline `qlcnic_dcb_aen_handler()` wrapper from `qlcnic_dcb.h`, then queues this file's work item.
- Netdevice DCB userspace integration happens by assigning `netdev->dcbnl_ops` in `__qlcnic_init_dcbnl_ops()` when DCB state is enabled.
- Operational app mappings are published to the kernel DCB app table so generic DCB tooling can query them.

## Risks

- Firmware bitfield formats differ between 82xx and 83xx. Using the wrong parser would corrupt app priorities, PFC validity, or PG bandwidth data.
- `qlcnic_dcb_peer_get_pg()` iterates peer PGs but checks `peer->tc_cfg[i]` inside the inner loop, so it may not report all TC/PG combinations as intended if mappings are sparse.
- The file is mostly read-only from the DCBNL perspective; callers expecting setters will not find configuration paths here.
- AEN free logic spins while `QLCNIC_DCB_AEN_MODE` is set, so stuck or never-running work can delay teardown.
- `qlcnic_83xx_dcb_query_cee_param()` ignores its `idx` argument and assumes a fixed mailbox response layout for all three parameter sets.

## Test/Build Signals

- Build signal: this file depends on DCBNL symbols and is meaningful only when `CONFIG_QLCNIC_DCB` enables registration through the header.
- Runtime capability signal: valid capability query should set `QLCNIC_DCB_STATE` only when firmware reports usable DCB/TSA/ETS limits.
- Runtime DCBNL signal: `netdev->dcbnl_ops` should become available after DCB attach/get-info, and DCBNL CEE queries should return operational/peer PG, PFC, app, and capability data.
- AEN signal: DCB change events should queue `qlcnic_dcb_aen_work`, refresh CEE parameters, clear AEN mode, and emit a CEE notification.
- Failure signal: invalid DCB configuration, invalid parameter type, failed DCBX capability/parameter query, or disabled DCB state should produce empty or error DCBNL responses.
