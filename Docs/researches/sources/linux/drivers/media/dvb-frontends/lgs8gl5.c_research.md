# Research: sources/linux/drivers/media/dvb-frontends/lgs8gl5.c

## Purpose
Implements a standalone Legend Silicon LGS-8GL5 DMB-TH/DTMB demodulator driver. It provides a legacy attach function and DVB frontend ops for initialization, tuning, status, and simple metrics.

## Important APIs and Data Structures
`struct lgs8gl5_state` holds the I2C adapter, config, and frontend. Register constants define reset, status, strength, inversion, and initialization addresses. The ops table advertises `SYS_DTMB`, 474-858 MHz, 8 MHz operation, and frontend callbacks.

## Control Flow
Attach allocates state, verifies a readable reset register, copies ops, and returns the frontend. Init writes an initial register sequence and soft-resets. `lgs8gl5_set_frontend()` rejects non-8 MHz bandwidth, tunes the RF tuner, closes any I2C gate, and calls `lgs8gl5_start_demod()`. Start-demod writes normal and alternate-address registers, soft-resets, waits for carrier, waits for lock, copies a detected parameter, and resets again. Status maps strength/status bits to DVB lock flags.

## Dependencies
Uses Linux I2C transfer APIs, delays, module/debug parameters, DVB frontend core, and `lgs8gl5.h`. Tuner interaction is through `fe->ops.tuner_ops`.

## Integration Points
Bridge drivers call `lgs8gl5_attach()`. DVB core uses the frontend ops. The driver also writes to `demod_address + 2`, an alternate I2C device path noted as not fully understood.

## Risks
The alternate-register device is explicitly marked unknown. Metric reporting is primitive: BER and ucblocks are always zero, and strength/SNR reuse a masked level register. Tuning only accepts 8 MHz bandwidth. Error handling often returns `-1` rather than detailed errno, making diagnosis harder.

## Test and Build Signals
Build depends on `CONFIG_DVB_LGS8GL5` and `EXPORT_SYMBOL(lgs8gl5_attach)`. Runtime signals are successful reset-register read, no I2C errors during init/start, carrier/lock bits appearing after polling, and stable TS output after set_frontend.
