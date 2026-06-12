# Research: sources/linux/drivers/media/usb/dvb-usb/dtt200u.h

## Purpose
This header defines the shared DTT200U driver interface, debug macros, reverse-engineered USB command constants, and the custom frontend attach prototype.

## Important APIs/Data Structures
- `dvb_usb_dtt200u_debug`, `deb_info`, and `deb_xfer` provide driver-specific debug categories.
- Read command constants include `GET_SPEED`, `GET_TUNE_STATUS`, `GET_RC_CODE`, `GET_CONFIGURATION`, `GET_AGC`, `GET_SNR`, `GET_VIT_ERR_CNT`, `GET_RS_ERR_CNT`, and `GET_RS_UNCOR_BLK_CNT`.
- Write command constants include `SET_INIT`, `SET_RF_FREQ`, `SET_BANDWIDTH`, `SET_PID_FILTER`, `RESET_PID_FILTER`, and `SET_STREAMING`.
- `dtt200u_fe_attach` is exported to the parent USB driver.

## Control Flow
The header has no runtime flow. Its command constants are used by `dtt200u.c` and `dtt200u-fe.c` to construct one-byte and multi-byte control messages over the common dvb-usb bulk endpoint.

## Dependencies
It includes `dvb-usb.h` and relies on the common dvb-usb type definitions. The protocol comments indicate values were reverse engineered, so they depend on the receiver firmware ABI.

## Integration Points
`dtt200u.c` uses the power, stream, PID, and remote command constants. `dtt200u-fe.c` uses tuning and metrics commands and exposes `dtt200u_fe_attach` declared here.

## Risks
The command values are firmware ABI constants and should not be changed without hardware validation. The comments document guessed protocol semantics; unsupported commands or status bytes may exist. Frequency programming is coupled to the documented 250 kHz division used in the frontend implementation.

## Test/Build Signals
Build signal is successful inclusion by both DTT200U source files. Runtime signals include correct behavior for init, frequency and bandwidth programming, PID table updates, stream toggling, remote reads, and frontend statistics queries.
