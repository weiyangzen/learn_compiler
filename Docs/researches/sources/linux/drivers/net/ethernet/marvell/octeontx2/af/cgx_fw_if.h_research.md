# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/cgx_fw_if.h

## Purpose
Defines the firmware command/event ABI used by non-secure software to communicate with CGX/RPM firmware through scratch registers.

## Important APIs/Data Structures
- Firmware version constants: `CGX_FIRMWARE_MAJOR_VER` and `CGX_FIRMWARE_MINOR_VER`.
- Error, speed, mode, command, event, status, and ownership enums define firmware-visible numeric IDs.
- `FIELD_SET()` wraps bitfield replacement with `FIELD_PREP()`.
- Event register bitfields (`EVTREG_*`, `RESP_*`) decode command responses, errors, MAC address, firmware data base, and link status.
- `struct cgx_lnk_sts` documents the packed link-status response.
- Command register bitfields (`CMDREG_*`, `CMDMTU_SIZE`, `CMDLINKCHANGE_*`, `CMDSETFEC`, `CMDMODECHANGE_*`, `LINKCFG_TIMEOUT`) encode software requests to firmware.

## Control Flow
Software writes a command ID and arguments to the command scratch register with ownership set to firmware. Firmware processes the command and writes an event/response scratch register with ack, event type, status, ID, and response fields. The interrupt handler decodes those fields and wakes command waiters or dispatches link events.

## Dependencies
Uses Linux `bitops.h` and `bitfield.h`. It is included by `cgx.h` and interpreted by `cgx.c` firmware command helpers.

## Integration Points
`cgx_fwi_cmd_send()`, `cgx_fwi_cmd_generic()`, link mode programming, FEC configuration, firmware version checks, and link event parsing all use these constants. The ABI must remain synchronized with firmware/ATF implementations.

## Risks
- Bitfield definitions are hardware/firmware ABI; wrong masks silently corrupt commands or responses.
- Mode IDs cross a base-index boundary, so link-mode encoding must handle modes above 41 correctly.
- Firmware major-version mismatch is treated as incompatible by `cgx.c`.

## Test/Build Signals
Build validation ensures constants and bitfield macros compile. Runtime validation includes successful firmware version query, link up/down commands, FEC commands, link mode changes, and correct asynchronous link-change decoding.
