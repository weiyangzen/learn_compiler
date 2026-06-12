# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/devlink/devlink.c

## Purpose
This file implements ixgbe devlink instance allocation, devlink info reporting, firmware flash/update hooks, firmware-activation reload support, and physical devlink port registration. E610 receives extended firmware and pending-update reporting; older ixgbe MAC types receive a smaller board, serial, OROM, and ETrack view.

## Important APIs/Data Structures
- `struct ixgbe_info_ctx` is a temporary reporting context containing a string buffer, pending inactive image versions, and device capabilities.
- `enum ixgbe_devlink_version_type` distinguishes running versus stored version reporting.
- `ixgbe_devlink_info_get()` is the `.info_get` devlink op.
- `ixgbe_devlink_reload_empr_start()` and `ixgbe_devlink_reload_empr_finish()` implement firmware activate reload through EMP reset.
- `ixgbe_devlink_ops` wires `.info_get`, `.flash_update`, reload callbacks, reload actions, and overwrite support.
- `ixgbe_allocate_devlink()` allocates devlink private storage as `struct ixgbe_adapter`.
- `ixgbe_devlink_register_port()` registers a physical devlink port using PCI function and DSN-derived switch ID.

## Control Flow
Info reporting allocates `ixgbe_info_ctx`, refreshes E610 firmware versions when needed, writes serial number from PCI DSN, reads the PBA string, then reports fixed board ID and running OROM/ETrack versions. For E610, it discovers device capabilities, fetches inactive OROM/NVM/netlist versions for banks with pending updates, reports running management/API/netlist details, and reports stored pending details.

Reload down is restricted to `ixgbe_mac_e610`. It checks pending update bits, rejects reload when there is no pending firmware or EMP reset is disabled, then calls `ixgbe_aci_nvm_update_empr()`. Reload up waits in 500 ms intervals for `IXGBE_FWSM_FW_VAL_BIT`, times out after the configured loop count, records `DEVLINK_RELOAD_ACTION_FW_ACTIVATE`, clears API mismatch and rollback flags, and refreshes firmware versions.

Allocation uses `devlink_alloc()` with `sizeof(*adapter)` private data, stores the devlink pointer in the adapter, and returns the adapter. Port registration fills physical port attributes and calls `devl_port_register()`.

## Dependencies
The file includes `ixgbe.h`, `devlink.h`, and `ixgbe_fw_update.h`. It depends on devlink core APIs, PCI DSN helpers, ixgbe firmware/NVM helpers, E610 ACI functions, firmware flash update implementation `ixgbe_flash_pldm_image`, and register access through `IXGBE_READ_REG()`.

## Integration Points
Probe code can call `ixgbe_allocate_devlink()` before adapter initialization and `ixgbe_devlink_register_port()` during registration. Devlink user commands enter through `ixgbe_devlink_ops`. Firmware update and reload integrate with `ixgbe_fw_update` and E610 firmware version cache. `ixgbe_adapter` fields `devlink`, `devlink_port`, `fw_emp_reset_disabled`, and `flags2` are directly updated.

## Risks
Most extended behavior is E610-only; calling reload on older devices returns `-EOPNOTSUPP`. Pending version reporting suppresses failed inactive-bank reads by clearing pending flags, so missing stored versions may indicate read failure rather than no pending image. Reload finish uses blocking `mdelay(500)` loops and depends on firmware setting `FWSM_FW_VAL_BIT`. `ixgbe_info_ctx` is heap-allocated for a single info request, and all error paths must free it, which this file handles through `free_ctx`.

## Test/Build Signals
Build signals include devlink API compatibility and presence of E610 firmware helper symbols. Runtime tests include `devlink dev info`, flash update with overwrite parameters, E610 pending firmware activation via devlink reload, no-pending-update rejection, EMP-disabled rejection, and devlink port visibility with correct physical function and switch ID.
