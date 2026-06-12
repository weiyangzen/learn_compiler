# Research: sources/linux/drivers/media/usb/gspca/stv06xx/stv06xx.c

## Purpose
`stv06xx.c` is the bridge/core driver for STV06xx and ST6422 gspca cameras. It handles USB bridge register I/O, common sensor I2C transport, sensor probing/dispatch, isochronous packet negotiation, frame chunk parsing, optional button input, and module registration.

## Important APIs and Data Structures
The file uses `struct sd` from `stv06xx.h`, sensor descriptors from `stv06xx_sensor.h`, and two module parameters: `dump_bridge` and `dump_sensor`. Exported local APIs include `stv06xx_write_bridge`, `stv06xx_read_bridge`, `stv06xx_write_sensor`, `stv06xx_write_sensor_bytes`, `stv06xx_write_sensor_words`, and `stv06xx_read_sensor`.

Important gspca callbacks are `stv06xx_config`, `stv06xx_init`, `stv06xx_init_controls`, `stv06xx_start`, `stv06xx_stopN`, `stv06xx_pkt_scan`, `stv06xx_isoc_init`, `stv06xx_isoc_nego`, `sd_int_pkt_scan`, `stv06xx_probe_error`, and `sd_disconnect`.

## Control Flow
Probe calls `stv06xx_config`, records bridge type from USB `driver_info`, optionally dumps bridge registers, then tries sensor probes in order: ST6422, VV6410, HDCS-1x00, HDCS-1020, and PB0100. Sensor probe success installs camera modes and any private state.

Initialization waits briefly, calls the selected sensor's `init`, and optionally dumps sensor registers. Control initialization delegates to the sensor descriptor. Start computes endpoint packet size from the selected altsetting, writes bridge ISO size, calls sensor `start`, and enables ISO streaming. Stop disables ISO streaming then calls sensor `stop`.

`stv06xx_pkt_scan` parses stream chunks with two-byte IDs and lengths. It recognizes SOF, EOF, frame-data, and small unknown metadata chunks; ST6422 data chunks receive special handling and initial bad lines are skipped. ISO negotiation starts at sensor maximum packet size and decrements toward the minimum if bandwidth must be renegotiated.

## Dependencies
The file depends on `stv06xx.h`, `stv06xx_sensor.h`, Linux USB APIs, optional `CONFIG_INPUT`, gspca isochronous support, and all sensor objects linked by the Makefile.

## Integration Points
The `sd_desc` bridges gspca core with sensor-specific callbacks. `device_table` maps Logitech/STV USB IDs to bridge constants. Sensor implementations call the bridge and I2C helpers defined here. `sd_disconnect` frees `sensor_priv` after gspca disconnect, and `probe_error` frees it on probe failure.

## Risks
The packet parser trusts chunk lengths after a bounds check and discards the current packet on malformed chunks. Sensor probe order matters because each probe may allocate or mutate state. `sensor_priv` ownership differs by sensor and control initialization, so error paths must avoid leaks or double frees. ISO negotiation mutates endpoint descriptors in the active config cache, which is a delicate gspca pattern. The source snapshot shows a duplicated function signature line near `stv06xx_init_controls`, a compile-risk signal if present literally.

## Test and Build Signals
Build validation must link all sensor descriptor symbols and compile optional input paths. Runtime validation should cover each bridge ID, each sensor probe path, ISO negotiation fallback, chunk parsing for compressed/raw frames, ST6422 skip behavior, button interrupt reports, module parameters for dumps, and cleanup on probe failure/disconnect.
