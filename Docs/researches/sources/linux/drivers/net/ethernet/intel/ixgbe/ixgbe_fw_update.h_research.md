# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_fw_update.h

## Purpose

This header exposes the ixgbe firmware update entry points used outside `ixgbe_fw_update.c`. It is the small public contract for devlink PLDM flashing and pending-update discovery.

## Important APIs/Data Structures

- `ixgbe_flash_pldm_image(struct devlink *devlink, struct devlink_flash_update_params *params, struct netlink_ext_ack *extack)` flashes a PLDM firmware image through devlink.
- `ixgbe_get_pending_updates(struct ixgbe_adapter *adapter, u8 *pending, struct netlink_ext_ack *extack)` returns a bitmap describing pending inactive-bank updates.
- The header relies on forward-visible types for `struct devlink`, `struct devlink_flash_update_params`, `struct netlink_ext_ack`, and `struct ixgbe_adapter`.

## Control Flow

There is no runtime control flow in this header. It declares the two functions implemented by the firmware update module so callers can invoke the flash workflow or query pending activation state.

## Dependencies

- The including translation unit must already provide or include declarations for devlink, netlink extended ACK, and ixgbe adapter types.
- The implementation behind these prototypes depends on E610 firmware/NVM commands and the PLDM firmware parser, but the header intentionally keeps those details hidden.

## Integration Points

- ixgbe devlink code can include this header to wire `.flash_update` handling to `ixgbe_flash_pldm_image()`.
- Reload, health, or devlink parameter paths can include this header to call `ixgbe_get_pending_updates()` before deciding whether activation work remains.
- The `extack` parameter integrates both functions with netlink-facing diagnostics.

## Risks

- The header does not encode the implementation restriction that PLDM flashing only supports E610 hardware; callers must handle `-EOPNOTSUPP`.
- `pending` is a raw `u8` bitmap whose bit meanings are defined in lower-level NVM command headers rather than in this header, so callers need matching ixgbe definitions.
- There are no stub implementations here for configurations that might omit firmware update support; build integration must ensure the C file is linked whenever these prototypes are referenced.

## Test/Build Signals

- Build signal: callers including this header should link successfully against `ixgbe_fw_update.c`.
- API signal: devlink flash paths should accept an `extack` and pass through user-visible failure reasons from `ixgbe_flash_pldm_image()`.
- Pending-update signal: consumers should observe `ixgbe_get_pending_updates()` returning zero with `*pending` cleared when no inactive-bank activation is outstanding.
