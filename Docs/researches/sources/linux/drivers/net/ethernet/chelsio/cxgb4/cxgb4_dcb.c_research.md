# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_dcb.c

## Purpose
`cxgb4_dcb.c` implements Data Center Bridging support for cxgb4 ports when `CONFIG_CHELSIO_T4_DCB` is enabled. It keeps per-port DCB state, consumes firmware DCB/DCBX update messages, mirrors negotiated application priorities into the kernel DCB tables, and exposes both IEEE 802.1Qaz and CEE-style operations through `dcbnl_rtnl_ops`.

## Important APIs/Data Structures
- `dcb_ver_array[]` maps firmware DCBX version numbers to log/debug strings.
- `cxgb4_dcb_state_init()`, `cxgb4_dcb_version_init()`, `cxgb4_dcb_reset()`, and `cxgb4_dcb_state_fsm()` manage the per-port `struct port_dcb_info` state machine.
- `cxgb4_dcb_handle_fw_update()` parses `struct fw_port_cmd` DCB payloads for control, PGID, PGRATE, PRIORATE, PFC, and APP_ID updates.
- Firmware mailbox helpers are built around `struct fw_port_cmd` plus `INIT_PORT_DCB_READ_*` and `INIT_PORT_DCB_WRITE_CMD` macros from the header.
- DCBNL callbacks such as `cxgb4_ieee_get_ets()`, `cxgb4_ieee_get_pfc()`, `cxgb4_ieee_getapp()`, `cxgb4_ieee_setapp()`, CEE `getpgtccfg`, `setpgtccfg`, `getpfccfg`, and `setapp` translate between kernel DCB objects and firmware tables.
- `cxgb4_dcb_ops` is the exported operation table installed by the main driver.

## Control Flow
Initialization zeroes `port_dcb_info`, preserves a previously chosen DCBX version when present, and starts in `CXGB4_DCB_STATE_START`. Firmware control messages drive the state machine into host-managed mode, firmware-incomplete mode, or firmware-all-synced mode. Non-control firmware DCB messages are accepted only after firmware-managed DCB has been selected; they update cached PG, bandwidth, TSA, PFC, and application-priority fields and may trigger an IEEE faux-sync once enough submessages have arrived.

Netlink reads generally query either cached state or firmware via `t4_wr_mbox()`. Netlink writes read-modify-write the relevant firmware table entry and apply the change immediately when the port is in host DCB mode. IEEE app operations convert between IEEE selector/priority conventions and firmware selector/priority-map encoding, while CEE operations use older `dcb_setapp()` semantics.

## Dependencies
This file includes `cxgb4.h`, which supplies `struct adapter`, `struct port_info`, `netdev2pinfo()`, mailbox access, firmware constants, and port state. It depends on Linux DCBNL APIs (`dcb_setapp`, `dcb_ieee_setapp`, `dcb_ieee_delapp`, `dcb_ieee_getapp_mask`) and on firmware DCB command layouts from the cxgb4 firmware API. It also uses network carrier/linkwatch helpers to signal DCB negotiation changes.

## Integration Points
The main driver calls the init/reset/update functions during port bring-up, link changes, and firmware event processing. `cxgb4_dcb_ops` integrates with rtnetlink/DCBNL users such as `dcbtool`, `lldpad`, and iproute2 DCB commands. `cxgb4_debugfs.c` reads the same `port_dcb_info` cache for `dcb_info`, and SGE queue debug output uses DCB priority, PGID, and PFC cache fields.

## Risks
State-machine correctness depends on firmware sending control messages before data messages; this file logs and drops data messages in START or HOST state. Several paths return firmware error codes directly after comparing against `FW_PORT_DCB_CFG_SUCCESS`, so callers may see nonstandard negative/positive values if firmware conventions change. Priority bit ordering is easy to get wrong because firmware stores some fields reversed, requiring `(7 - priority)` shifts and `bitswap_1()`. Application table capacity is fixed at eight entries, and writes fail with `-EBUSY` when full.

## Test/Build Signals
Build coverage requires `CONFIG_CHELSIO_T4_DCB` and successful linkage of `cxgb4_dcb_ops`. Runtime signals include firmware DCB negotiation logs, `dcb_info` debugfs output, DCBNL get/set operations for ETS/PFC/app entries, linkwatch updates after all-synced and incomplete transitions, and error-free mailbox reads/writes for PGID, PGRATE, PFC, and APP_ID tables.
