# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_dcb.h

## Purpose
`cxgb4_dcb.h` declares the cxgb4 Data Center Bridging interface shared by the main driver, DCB implementation, and debugfs code. It defines DCBX capability masks, firmware command initialization helpers, state-machine enums, the per-port DCB cache, and conditional stubs for builds without Chelsio T4 DCB support.

## Important APIs/Data Structures
- `CXGB4_DCBX_FW_SUPPORT` and `CXGB4_DCBX_HOST_SUPPORT` encode firmware-managed and host-managed DCBX capabilities.
- `INIT_PORT_DCB_CMD()` and its read/write wrappers initialize `struct fw_port_cmd` mailbox requests for local, peer, sync, and write DCB operations.
- `IEEE_FAUX_SYNC()` lets IEEE update submessages promote the state machine when firmware does not send the same all-synced sequencing as CEE.
- `enum cxgb4_dcb_state`, `enum cxgb4_dcb_state_input`, and `enum cxgb4_dcb_fw_msgs` define the driver state and cached firmware submessage bitmap.
- `struct port_dcb_info` is the central per-port DCB cache containing state, supported capabilities, DCBX version, PG/PFC fields, ETS rates/TSA, and up to eight application-priority records.
- Exported declarations include `cxgb4_dcb_state_init()`, `cxgb4_dcb_version_init()`, `cxgb4_dcb_reset()`, `cxgb4_dcb_state_fsm()`, `cxgb4_dcb_handle_fw_update()`, `cxgb4_dcb_ops`, `bitswap_1()`, and `dcb_ver_array[]`.

## Control Flow
When DCB support is compiled in, consumers include this header to initialize mailbox commands, inspect or mutate `port_info.dcb`, and call the DCB state/update entry points. When support is compiled out, only a no-op `cxgb4_dcb_state_init()` and `CXGB4_DCB_ENABLED false` remain, allowing common code to compile with DCB paths disabled.

## Dependencies
The header depends on Linux netdevice and DCBNL headers and on firmware command definitions made visible through including translation units. The command macros assume `FW_PORT_CMD`, `FW_CMD_*`, `FW_PORT_ACTION_*`, and `FW_LEN16()` are available. `struct port_dcb_info` is embedded in `struct port_info` from the wider cxgb4 driver.

## Integration Points
`cxgb4_dcb.c` provides the declared implementation, `cxgb4_debugfs.c` reads the cached DCB state under `CONFIG_CHELSIO_T4_DCB`, and queue/debug paths use the DCB priority and PFC fields. Main port setup code can use `CXGB4_DCB_ENABLED` and the conditional declarations without carrying its own Kconfig-specific branches.

## Risks
The command initialization macros directly write big-endian firmware fields and rely on a local variable named consistently with the `FW_LEN16(pcmd)` expression. `CXGB4_MAX_PRIORITY` and `CXGB4_MAX_TCS` are tied to the app-table limit, so expanding firmware support requires auditing all fixed-size arrays. The disabled-build section provides only a subset of stubs; callers must not reference full DCB APIs unless guarded by `CONFIG_CHELSIO_T4_DCB`.

## Test/Build Signals
Build validation should cover both `CONFIG_CHELSIO_T4_DCB=y` and disabled configurations. Enabled builds should resolve `cxgb4_dcb_ops` and the state/update functions, while disabled builds should still compile common driver paths that call `cxgb4_dcb_state_init()` and inspect `CXGB4_DCB_ENABLED`.
