# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_flash.h

## Purpose
This header defines the packet sizes, commands, response fields, capability bits, and public flash APIs used by the IOSM modem flashing implementation.

## Important APIs/Data Structures
The exported API set mirrors the flash implementation: PSI boot, EBL boot, EBL capability setup, link establishment, SWID read, and FLS send. `enum iosm_flash_package_type` names EBL command IDs. `struct iosm_flash_msg_control` models out-of-session commands, `struct iosm_flash_data` is the EBL packet header, `struct iosm_swid_table` captures returned SWID data, and `struct iosm_ebl_error` holds modem error details.

## Control Flow
Constants define the size contract for command framing: EBL header size, write and double-word payload sizes, link-establishment response size, ACK sizes, and erase polling cadence. The implementation uses these to select frame length and validate modem responses.

## Dependencies
The header relies on `struct iosm_devlink`, `struct iosm_imem`, and Linux firmware types through including translation units.

## Integration Points
Used by `iosm_ipc_flash.c`, and indirectly by devlink flash update code and IMEM initialization that establishes the flashing channel.

## Risks
Command IDs and field offsets are protocol constants. Incorrect values in `EBL_*` indexes or packet-size macros can corrupt capability negotiation or make responses appear malformed.

## Test/Build Signals
Builds should validate declarations against callers. Runtime validation comes from clean EBL command/response transactions, valid SWID output, and erase/write sequences completing within defined timeouts.
