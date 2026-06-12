# Research: sources/linux/drivers/media/dvb-frontends/as102_fe.c

## Purpose
This file adapts Abilis AS102 device-specific command callbacks into a Linux DVB-T frontend. It does not drive I2C registers directly; instead it calls function pointers supplied by the AS102 host driver.

## Important APIs/data structures
- `struct as102_state` stores the frontend name, callback table, private host context, eLNA configuration, and embedded `struct dvb_frontend`.
- `as102_attach()` allocates state, copies frontend ops, sets the callback/private context, and returns the frontend.
- `as102_fe_set_frontend()` converts DVB cache properties into `struct as10x_tune_args` and calls `ops->set_tune`.
- `as102_fe_get_frontend()`, `as102_fe_read_status()`, and stat readers call `get_tps`, `get_status`, and `get_stats`.
- `as102_fe_ts_bus_ctrl()` delegates stream acquisition/release to `ops->stream_ctrl`.

## Control flow
Attach builds a DVB frontend around caller-supplied operations. Set-frontend maps DVB-T bandwidth, modulation, hierarchy, code rate, guard interval, and transmission mode into AS10x wire values and asks firmware to tune. Get-frontend reads TPS values back and converts them into DVB properties. Status maps firmware tune states to DVB `FE_HAS_*` flags, while BER, signal strength, SNR, and uncorrected-block readers return values from AS10x status/stat structures.

## Dependencies
The file depends on DVB frontend APIs, slab allocation, `as102_fe.h`, and packed AS10x command/status structures from `as102_fe_types.h`. Functional hardware access is entirely dependent on the callback table supplied by the parent driver.

## Integration points
The parent AS102 USB/SPI driver calls `as102_attach()` with command callbacks and a private transport context. DVB core then calls this frontend, and this file translates those calls back into parent firmware commands.

## Risks
Callback pointers are trusted after attach; missing callbacks would lead to null calls. Unsupported or automatic DVB parameters are mapped to AS10x unknown constants, so firmware behavior is the final arbiter. The state owns only a shallow pointer to the ops table and private context, so parent lifetime must exceed frontend lifetime.

## Test/build signals
Build requires `CONFIG_DVB_AS102_FE` and DVB core. Runtime signals include successful `as102_attach()`, firmware accepting tune commands, `read_status()` reaching `FE_HAS_LOCK`, and nonzero demod stats from `get_stats`.
