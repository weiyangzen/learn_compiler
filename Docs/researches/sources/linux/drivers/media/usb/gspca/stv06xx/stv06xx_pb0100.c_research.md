# Research: sources/linux/drivers/media/usb/gspca/stv06xx/stv06xx_pb0100.c

## Purpose
`stv06xx_pb0100.c` implements the Photobit PB-0100 sensor backend for STV06xx bridge cameras. It provides mode setup, sensor initialization, start/stop control, automatic/manual gain and exposure controls, and red/blue balance adjustment.

## Important APIs and Data Structures
`struct pb0100_ctrls` clusters autogain, gain, exposure, red/blue balance, natural light, and target controls. `pb0100_mode` exposes 320x240 cropped VGA and 352x288 raw `V4L2_PIX_FMT_SGRBG8`. Control callbacks include `pb0100_s_ctrl`, `pb0100_init_controls`, `pb0100_set_gain`, `pb0100_set_red_balance`, `pb0100_set_blue_balance`, `pb0100_set_exposure`, `pb0100_set_autogain`, and `pb0100_set_autogain_target`.

Sensor lifecycle functions are `pb0100_probe`, `pb0100_init`, `pb0100_start`, `pb0100_stop`, and `pb0100_dump`.

## Control Flow
The probe reads `PB_IDENT` and accepts sensors whose high byte is `0x64`, then installs the PB0100 mode table. Control init allocates `pb0100_ctrls`, creates standard and custom controls, stores the struct in `sensor_priv`, and clusters manual controls behind autogain.

`pb0100_init` writes a fixed bridge and sensor initialization sequence: reset, chip disable, gain defaults, auto-exposure bounds, black-level setup, timing, and bridge registers. `pb0100_start` reads the negotiated isochronous packet size to choose row speed, programs the sensor window based on mode flags, configures bridge X/Y controls and scan rate, then enables the sensor. `pb0100_stop` aborts the frame and clears the run bit in `PB_CONTROL`.

## Dependencies
The file depends on `stv06xx_pb0100.h`, common STV06xx bridge/sensor write helpers, V4L2 controls, USB altsetting introspection, and Linux allocation helpers.

## Integration Points
The PB0100 sensor descriptor is in the header and is probed by `stv06xx.c`. `sensor_priv` changes role: after control initialization it holds `struct pb0100_ctrls`. The bridge core invokes start/stop after ISO packet-size negotiation.

## Risks
Initialization is explicitly marked as needing table cleanup and has little error handling; many writes ignore return status. `pb0100_stop` contains a duplicated `goto out` line in the snapshot, harmless but a source-quality signal. Custom control IDs use `V4L2_CTRL_CLASS_USER + 0x1000/0x1001`; collisions are possible if not coordinated. `pb0100_s_ctrl` appears to handle ID `+0x1001` as autogain target while the target config uses `+0x1000`, which may indicate a control dispatch bug in this snapshot.

## Test and Build Signals
Build validation should catch descriptor linkage and custom control setup. Runtime tests should verify PB0100 identity, both modes, packet-size-dependent row speed, cropped/non-cropped windows, autogain cluster behavior, manual exposure/gain/red/blue writes, stop/start recovery, and absence of `sensor_priv` leaks.
