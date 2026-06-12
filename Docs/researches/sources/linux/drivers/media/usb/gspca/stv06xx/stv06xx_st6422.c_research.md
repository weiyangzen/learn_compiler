# Research: sources/linux/drivers/media/usb/gspca/stv06xx/stv06xx_st6422.c

## Purpose
`stv06xx_st6422.c` implements support for the integrated ST6422 sensor/bridge variant. Unlike other STV06xx sensors, it uses direct bridge register writes instead of I2C.

## Important APIs and Data Structures
`st6422_mode` exposes 162x120 and 324x240 `V4L2_PIX_FMT_SGRBG8` modes, with comments explaining extra garbage lines skipped by the common packet scanner. Controls include brightness, contrast, exposure, and gain. Helper functions are `setbrightness`, `setcontrast`, `setgain`, `setexposure`, `st6422_s_ctrl`, `st6422_init_controls`, `st6422_probe`, `st6422_init`, `st6422_start`, and `st6422_stop`.

## Control Flow
The probe succeeds only when `sd->bridge == BRIDGE_ST6422`, then installs the ST6422 mode table. Init replays a local bridge-register table that disables capture, sets image, gain, brightness, contrast, exposure, and commits settings. Control writes update bridge registers and then write `0x143f = 0x01` to commit. Start selects the size register value based on mode `priv` and commits it; common `stv06xx_start` then enables ISO streaming. Stop only logs and returns success.

## Dependencies
The implementation depends on `stv06xx_st6422.h`, common bridge write helper `stv06xx_write_bridge`, V4L2 controls, and the common STV06xx packet scanner's ST6422-specific line skipping.

## Integration Points
The ST6422 descriptor is probed first by `stv06xx.c`. The common packet scanner checks `BRIDGE_ST6422`, treats data chunk IDs by high byte, and skips the first four lines using `sd->to_skip`.

## Risks
All behavior is direct magic bridge writes with comments indicating incomplete understanding. Stop does not explicitly power down or disable sensor-specific state, relying on the bridge core's ISO disable. The advertised 324x240 mode has `sizeimage = 324 * 244`, intentionally larger than visible height, which consumers and tests must understand. Control writes are committed after each setting, so partial failures can leave mixed state.

## Test and Build Signals
Build validation requires descriptor linkage and bridge helper visibility. Runtime tests should cover ST6422 USB IDs, both modes, initial bad-line skipping, brightness/contrast/gain/exposure controls, commit writes, and clean stop/start cycles.
