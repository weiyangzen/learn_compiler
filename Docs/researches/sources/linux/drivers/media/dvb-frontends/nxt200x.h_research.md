# Research: sources/linux/drivers/media/dvb-frontends/nxt200x.h

## Purpose
This header defines the public attach interface and configuration structure for NXT2002/NXT2004 ATSC/QAM demodulators.

## Important APIs/Data Structures
`typedef enum nxt_chip_t` names `NXTUNDEFINED`, `NXT2002`, and `NXT2004` for internal chip classification. `struct nxt200x_config` carries the demodulator I2C address and optional `set_ts_params(struct dvb_frontend *fe, int is_punctured)` callback used by board code to switch transport-stream clocking for VSB versus QAM. `nxt200x_attach()` returns a configured `dvb_frontend`.

## Control Flow
The only control flow is the Kconfig guard. With `CONFIG_DVB_NXT200X` reachable, the real attach symbol is declared. Otherwise, an inline stub logs a warning and returns `NULL`.

## Dependencies
It includes DVB frontend and firmware declarations. The implementation in `nxt200x.c` supplies firmware loading, chip detection, and frontend operations.

## Integration Points
Bridge drivers include this header, pass demod I2C address and TS callback, then register the returned frontend with DVB core. The disabled-driver stub lets the same board code compile when the frontend driver is omitted.

## Risks
The transport callback uses a boolean-like `is_punctured` integer rather than a typed mode, so callers must preserve the VSB/QAM convention used by the implementation. Firmware filenames are defined in the C file rather than here, so board code cannot discover them through the public contract.

## Test/Build Signals
Compile coverage is controlled by `CONFIG_DVB_NXT200X`. Runtime success is visible when `nxt200x_attach()` returns non-NULL and later firmware initialization succeeds for the detected chip.
