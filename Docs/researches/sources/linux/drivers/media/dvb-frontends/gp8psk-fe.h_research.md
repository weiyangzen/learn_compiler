# Research: sources/linux/drivers/media/dvb-frontends/gp8psk-fe.h

## Purpose
`gp8psk-fe.h` defines the command protocol and parent-driver callback interface used by the Genpix GP8PSK frontend facade.

## Important APIs/Data Structures
The header defines USB command IDs such as `GET_8PSK_CONFIG`, `TUNE_8PSK`, `GET_SIGNAL_STRENGTH`, `SET_LNB_VOLTAGE`, and DiSEqC/tone commands. It also defines status bit masks, advanced modulation IDs, firmware revision constants, and `GP8PSK_FW_VERS()`. `struct gp8psk_fe_ops` supplies `in`, `out`, and `reload` callbacks. `gp8psk_fe_attach()` constructs the frontend.

## Control Flow
No executable logic is present except the firmware-version macro. The `.c` file consumes command IDs to format parent transport requests.

## Dependencies
It includes `<linux/types.h>` for fixed-width types and `bool`. The attach declaration depends on `struct dvb_frontend` being visible or forward-declared by users.

## Integration Points
The parent USB driver includes this header to issue firmware commands and provide callback functions. The frontend implementation uses the same constants to translate DVB operations into GP8PSK protocol operations.

## Risks
The command constants are hardware/firmware ABI; changing them breaks the transport. Some modulation labels are compatibility aliases, so consumers must not assume they map only to standards named in comments.

## Test/Build Signals
Compile tests should cover both the parent driver and `gp8psk-fe.c`. Runtime tests should verify firmware version decoding and that all command constants used by the frontend are implemented by the parent transport.
