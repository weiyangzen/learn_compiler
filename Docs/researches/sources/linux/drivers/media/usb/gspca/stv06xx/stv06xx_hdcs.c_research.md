# Research: sources/linux/drivers/media/usb/gspca/stv06xx/stv06xx_hdcs.c

## Purpose
`stv06xx_hdcs.c` implements the HDCS-1000/1100 and HDCS-1020 sensor backends for the STV06xx bridge driver. It probes sensor identity, sets raw Bayer modes, initializes sensor timing/window registers, exposes gain/exposure controls, and starts/stops sensor power state.

## Important APIs and Data Structures
Two mode tables advertise `V4L2_PIX_FMT_SGRBG8` for HDCS-1x00 and HDCS-1020 dimensions. `enum hdcs_power_state` tracks sleep/idle/run, and private `struct hdcs` records current size, visible array bounds, exposure timing constants, and PGA sample timing.

Key functions are `hdcs_reg_write_seq`, `hdcs_set_state`, `hdcs_reset`, `hdcs_set_exposure`, `hdcs_set_gains`, `hdcs_set_gain`, `hdcs_set_size`, `hdcs_init_controls`, `hdcs_probe_1x00`, `hdcs_probe_1020`, `hdcs_init`, `hdcs_start`, `hdcs_stop`, and `hdcs_dump`.

## Control Flow
The bridge core tries `hdcs_probe_1x00` and `hdcs_probe_1020` after earlier sensors. Each probe reads `HDCS_IDENT`, selects the matching mode table, allocates `struct hdcs`, and fills sensor-specific geometry and exposure timing constants.

`hdcs_init` optionally enables STV0600 emulation for STV602, applies bridge init registers, soft-resets the sensor, writes common sensor init registers, enables continuous frame capture, writes timing control, and centers the sensor window. `hdcs_start` sets run state; `hdcs_stop` sets sleep state. Control writes update PGA gains or compute row/sub-row exposure values from the requested exposure and write sensor register batches while temporarily stopping/restarting capture.

## Dependencies
The implementation depends on `stv06xx_hdcs.h`, the common STV06xx bridge/sensor I2C helpers, V4L2 controls, and Linux allocation helpers.

## Integration Points
Sensor descriptors are defined in `stv06xx_hdcs.h` and point into this file's probe/init/control/start/stop/dump functions. The active bridge calls them through `struct stv06xx_sensor`. `sensor_priv` holds `struct hdcs` after a successful probe.

## Risks
Exposure math is derived from datasheet timing formulas and uses integer arithmetic; bad constants can cause clipping or flicker. `hdcs_reg_write_seq` rejects `len >= I2C_MAX_BYTES`, which leaves one possible batch slot unused by design. State tracking assumes control-register writes succeed before updating local power state. The source snapshot contains duplicated local declaration text in `hdcs_set_size`, which is a build hygiene risk if literal.

## Test and Build Signals
Build signals include successful linkage with both HDCS descriptors. Runtime tests should verify sensor identity `0x08` and `0x10` paths, mode geometry, exposure and gain controls, centered window programming, STV602 emulation handling, sleep/run transitions, and optional sensor dump output.
