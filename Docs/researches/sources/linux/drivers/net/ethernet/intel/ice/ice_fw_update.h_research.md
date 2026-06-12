# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_fw_update.h

## Purpose
`ice_fw_update.h` declares the public firmware-update helpers implemented by `ice_fw_update.c`. It is the narrow interface other ICE driver modules use for devlink flashing, pending update discovery, and low-level NVM block programming.

## Important APIs/Data Structures
- `ice_devlink_flash_update(struct devlink *, struct devlink_flash_update_params *, struct netlink_ext_ack *)` is the devlink flash update entry point.
- `ice_get_pending_updates(struct ice_pf *, u8 *pending, struct netlink_ext_ack *)` returns a bitmap of pending activation components.
- `ice_write_one_nvm_block(struct ice_pf *, u16 module, u32 offset, u16 block_size, u8 *block, bool last_cmd, u8 *reset_level, struct netlink_ext_ack *)` writes one firmware block and optionally reports reset level.
- The header relies on forward-visible ICE, devlink, and netlink types from includers; it does not define any new structs.

## Control Flow
This header has no runtime control flow. It gates access to the firmware-update implementation through prototypes protected by `_ICE_FW_UPDATE_H_`.

## Dependencies
- Requires callers to include or otherwise have declarations for `struct ice_pf`, `struct devlink`, `struct devlink_flash_update_params`, and `struct netlink_ext_ack`.
- The implementation behind these prototypes depends on AdminQ, NVM locks, PLDM firmware parsing, and devlink status reporting.

## Integration Points
- Included by driver code that wires ICE devlink operations.
- Exposes `ice_write_one_nvm_block()` for any internal path that needs a single NVM write with firmware completion validation.
- Exposes pending update state to devlink reload or firmware-version reporting code.

## Risks
- The prototypes do not encode important preconditions. In particular, `ice_write_one_nvm_block()` expects the NVM resource to be acquired by the caller.
- `pending` is a raw `u8` bitmap whose bit meanings are AdminQ activation flags; callers must not treat it as an arbitrary boolean.

## Test/Build Signals
- Header build signal is primarily include hygiene: all consumers must have the required ICE/devlink/netlink type declarations.
- Link-time validation ensures the three declarations continue to match `ice_fw_update.c`.
