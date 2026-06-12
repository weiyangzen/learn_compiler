# Research: sources/linux/drivers/net/ethernet/mellanox/mlxfw/mlxfw_fsm.c

## Purpose
`mlxfw_fsm.c` implements the shared Mellanox firmware flashing state machine. It validates MFA2 firmware, locks the device FSM, optionally reactivates firmware, downloads applicable components block by block, verifies each component, activates the image, reports devlink progress, and handles errors through netlink extack.

## Important APIs And Data Structures
- Public entry: `mlxfw_firmware_flash()`.
- FSM helpers: `mlxfw_fsm_state_wait()`, `mlxfw_fsm_reactivate()`, `mlxfw_flash_component()`, and `mlxfw_flash_components()`.
- Error tables map `enum mlxfw_fsm_state_err` and reactivation statuses to Linux errnos and messages.
- `struct mlxfw_mfa2_component` supplies component index, data pointer, and data size parsed from MFA2.
- `struct mlxfw_dev_ops` callbacks perform device-specific firmware commands.

## Control Flow
The flash entry checks the MFA2 fingerprint, initializes an MFA2 file object, locks the firmware FSM, waits for the locked state, attempts reactivation if supported, then finds components matching the device PSID. For each component, it queries maximum size, alignment, and write size; starts component update; waits for download state; sends aligned blocks through `fsm_block_download()`; requests verification; and waits back to locked state.

After all components are verified, the implementation activates the image, waits for locked state, releases the FSM handle, finalizes the MFA2 file, and sends completion status. On download or verify errors it cancels the FSM component; on outer errors it releases the FSM handle and frees the MFA2 parser state.

## Dependencies
- `mlxfw.h` callback contract and logging macros.
- MFA2 parser API from `mlxfw_mfa2.h`.
- Kernel delay, module, devlink flash status, and netlink extack APIs.

## Integration Points
- Called by Mellanox device drivers that expose devlink firmware flash.
- Uses device-specific callback implementations to translate generic FSM steps into hardware commands.
- Uses MFA2 parser code to select PSID-matching components and obtain decompressed component data.
- Reports user-facing flash progress via devlink status notifications.

## Risks
- The block download loop aligns offsets upward but uses component size for the final block; alignment and max-write calculations must never produce zero block sizes.
- Timeout waiting for FSM state changes can leave firmware update in an uncertain state, so cancel/release paths are critical.
- Error mapping is user-visible; incorrect mapping can mislead recovery actions.
- Reactivation support changes component update semantics and warning messages.

## Test/Build Signals
- Build signals include exported `mlxfw_firmware_flash()` resolving when `CONFIG_MLXFW` is reachable.
- Runtime validation includes devlink flash of valid MFA2 images, PSID mismatch failures, component-too-large failures, FSM timeout handling, and callback error propagation.
- Fault injection should cover each callback failure and ensure FSM handles are released and MFA2 memory is freed.
