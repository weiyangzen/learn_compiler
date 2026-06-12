# Research: sources/linux/drivers/media/usb/ttusb-dec/ttusbdecfe.h

## Purpose
Public local header for the TTUSB DEC frontend shim. It defines the configuration callback contract and attach functions used by the DEC USB driver.

## Important APIs/Data Structures
- `struct ttusbdecfe_config` contains `send_command`, the callback used by frontend ops to send DEC firmware commands.
- `ttusbdecfe_dvbt_attach` creates a DVB-T frontend.
- `ttusbdecfe_dvbs_attach` creates a DVB-S frontend.

## Control Flow
The header has no executable flow. `ttusb_dec.c` fills the config, calls the appropriate attach function, and the resulting frontend later calls back through `send_command`.

## Dependencies
Includes `<linux/dvb/frontend.h>` for `struct dvb_frontend` declarations and frontend-related types.

## Integration Points
This is the compile-time bridge between `ttusb_dec.c` and `ttusbdecfe.c`. It keeps USB command transport out of frontend operation implementation while allowing frontend callbacks to issue commands.

## Risks
The callback signature is the ABI between the two local objects; changing it requires synchronized edits. A NULL or incorrectly implemented `send_command` breaks every frontend operation after attach.

## Test/Build Signals
Build catches prototype mismatches between the DEC driver and frontend shim. Runtime validation is frontend attach followed by successful tune/status command traffic.
