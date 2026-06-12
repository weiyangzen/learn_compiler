# Research: sources/linux/drivers/media/usb/dvb-usb-v2/anysee.c

## Purpose
This file implements the Anysee E30/E7 DVB USB driver. It supports multiple DVB-T, DVB-C, DVB-S/S2, DVB-T2/C, combo, and CI-capable board revisions behind a shared USB bulk command protocol.

## Important APIs/data structures
`anysee_ctrl_msg()` is the USB transport primitive and handles Anysee's one-send/two-receive transaction pattern. Register helpers (`anysee_read_reg()`, `anysee_write_reg()`, mask helpers) manage GPIO-like bridge registers. `anysee_master_xfer()` implements the I2C adapter. Major callbacks are `anysee_read_config()`, `anysee_frontend_attach()`, `anysee_tuner_attach()`, `anysee_frontend_ctrl()`, `anysee_streaming_ctrl()`, `anysee_get_rc_config()`, `anysee_ci_init()`, `anysee_init()`, and `anysee_exit()`.

## Control Flow
The dvb-usb-v2 core probes the USB ID, reads hardware info twice via `anysee_read_config()`, then attaches demods and tuners according to `state->hw`. Combo devices use GPIO register masks to select active demod and IF/tuner routing. `anysee_init()` selects USB alternate setting 0, lights the LED, enables IR, and registers CI when the hardware branch marked `has_ci`. Streaming is toggled through `CMD_STREAMING_CTRL`.

## Dependencies
The driver depends on `anysee.h`, `dvb_usb.h`, DVB PLL, TDA10023, MT352, ZL10353, TDA18212, CX24116, STV0900, STV6110, ISL6423, CXD2820R, RC core, I2C, and EN50221 CI support.

## Integration Points
`anysee_props` wires the driver into dvb-usb-v2 with generic bulk endpoints `0x01`/`0x81`, stream endpoint `0x82`, read-config, I2C, frontend/tuner attach, frontend control, streaming, RC, init, and exit callbacks. The CI implementation registers `dvb_ca_en50221` callbacks against adapter 0. TDA18212 is created as an I2C client and shared across multiple frontends by copying tuner ops.

## Risks
Hardware behavior is board-revision dependent and mostly controlled by hard-coded register masks. The USB protocol requires an extra bulk receive and retries; missed or stale replies can break command sequencing. Some branches probe TDA18212 by reading a magic value. CI readiness is time-based after reset, and slot status depends on GPIO state. Only one dynamically created I2C client is tracked.

## Test/Build Signals
Build signals require all referenced demod/tuner/CI symbols. Runtime signals include firmware/hardware info logging, successful Anysee hardware branch selection, frontend count for combo boards, tuner attach success, LED/IR enable commands, RC NEC key events, CI registration for E7 boards, and MPEG-TS data from bulk endpoint `0x82`.
