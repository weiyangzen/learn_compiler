# Research: sources/linux/drivers/media/usb/dvb-usb-v2/dvbsky.c

## Purpose
This file implements DVBSky, TechnoTrend, TerraTec Rev.4, and MyGica USB DVB receivers using a shared Cypress-style bulk control protocol. It supports satellite and terrestrial/cable variants, CI controllers, RC polling, MAC reads, frontend operation hooks, and stream control.

## Important APIs/data structures
`struct dvbsky_state` stores fixed input/output command buffers, lock tracking, I2C clients for demod/tuner/CI, and saved frontend hooks. `dvbsky_usb_generic_rw()` wraps generic bulk I/O with private buffers. Key functions include `dvbsky_i2c_xfer()`, `dvbsky_stream_ctrl()`, `dvbsky_gpio_ctrl()`, `dvbsky_rc_query()`, `dvbsky_usb_set_voltage()`, `dvbsky_usb_read_status()`, several model-specific attach functions, and `dvbsky_frontend_detach()`.

## Control Flow
The v2 core probes using per-model property tables. `dvbsky_identify_state()` toggles GPIO reset lines and always returns warm. The I2C adapter maps one- or two-message transfers to bridge commands `0x08`/`0x09`. Attach callbacks create demod/tuner clients such as M88DS3103+TS2020 or SI2168+SI2157, optionally SP2 CI, then hook frontend read-status or set-voltage methods. Streaming sends a stop/reset command and optionally a start command.

## Dependencies
The file depends on `dvb_usb.h`, `m88ds3103.h`, `ts2020.h`, `sp2.h`, `si2168.h`, `si2157.h`, RC core, I2C module probing, and dvb-usb-v2 generic bulk helpers.

## Integration Points
Each `dvb_usb_device_properties` table supplies generic bulk endpoints `0x01`/`0x81`, I2C, model-specific frontend attach, shared detach, init, RC, streaming, identify, and sometimes MAC read. CI devices integrate through the SP2 module and a bridge `ci_control` callback.

## Risks
The shared state has one set of I2C client pointers, matching the one-adapter property tables. I2C transfers are capped at two messages and 60 bytes. Frontend ops are overwritten and must be restored only by module teardown. Some MyGica products alter SI2168 TS mode based on USB product ID. RC can be disabled by module parameter.

## Test/Build Signals
Build requires the listed demod/tuner/CI modules. Runtime signals include GPIO reset commands during identify, MAC read from EEPROM address `0x51` where configured, RC5 key events, frontend/tuner client creation, CI client creation for CI models, lock-triggered FIFO resync, and transport stream delivery on bulk endpoint `0x82`.
