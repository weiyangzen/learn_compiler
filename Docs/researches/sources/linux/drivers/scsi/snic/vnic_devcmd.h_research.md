# Research: sources/linux/drivers/scsi/snic/vnic_devcmd.h

## Purpose
This header defines the vNIC firmware device-command ABI used by `vnic_dev.c`, including command encoding macros, command IDs, status/error values, notify/firmware-info structures, and devcmd2 ring/result formats.

## Important APIs/Data Structures
Core macros encode command direction, flags, vNIC type, and command number: `_CMDC()`, `_CMDCNW()`, `_CMD_DIR()`, `_CMD_FLAGS()`, `_CMD_VTYPE()`, and `_CMD_N()`. `enum vnic_devcmd_cmd` includes commands for firmware info, device spec, stats, notify, open/close/init/enable/disable, capability, and devcmd2 initialization. Important structures include `vnic_devcmd_fw_info`, `vnic_devcmd_notify`, `vnic_devcmd`, `vnic_devcmd2`, and `devcmd2_result`.

## Control Flow
`vnic_dev.c` prepares arguments, chooses a command ID, posts it through devcmd2, and interprets result structures defined here. Notify commands install or remove a DMA notification buffer; stats and firmware-info commands pass DMA addresses to firmware.

## Dependencies
The header is pure ABI definition and depends only on fixed-width kernel integer types. It is included by `vnic_dev.h` and `vnic_dev.c`.

## Integration Points
`snic_main.c`, `snic_res.c`, and `snic_attrs.c` indirectly rely on these command definitions through vNIC helper APIs. Firmware must implement the same command numbers and ring layout.

## Risks
Command encoding bit widths are fixed; adding values beyond masks would silently corrupt encoded commands. Devcmd2 result ring size and descriptor size are fixed constants. Host and firmware must agree on little-endian fields and result color semantics.

## Test/Build Signals
Build coverage checks constants and struct visibility. Runtime signals include devcmd2 initialization success, correct handling of `ERR_ECMDUNKNOWN` for enable fallback, valid stats/notify/spec results, and no command timeouts.
