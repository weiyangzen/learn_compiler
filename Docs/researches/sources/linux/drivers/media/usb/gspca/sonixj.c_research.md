# Research: sources/linux/drivers/media/usb/gspca/sonixj.c

## Purpose

`sonixj.c` is the GSPCA subdriver for Sonix SN9C102P, SN9C105, SN9C110, and SN9C120 JPEG USB cameras. It bridges many USB product IDs to bridge/sensor combinations, initializes the selected Sonix bridge and image sensor, exposes V4L2 controls, builds JPEG headers, scans isochronous packets into JPEG frames, and optionally reports a camera-button interrupt event through the input subsystem.

## Important APIs and Data Structures

- `struct sd` embeds `struct gspca_dev` first, then stores V4L2 control pointers, autogain state, packet accounting, dynamic JPEG quality state, bridge/sensor identity, device flags, cached Sonix registers, and a per-device JPEG header.
- `enum sensors` enumerates supported sensors including ADCM1700, GC0307, HV7131R, MI0360 variants, MT9V111, OM6802, OV76xx, PO1030/PO2030N, SOI768, and SP80708.
- `cif_mode` and `vga_mode` define supported JPEG capture sizes and the `.priv` mode selector used by start-time register programming.
- `sn_*` bridge tables provide register defaults indexed by sensor, while `*_sensor_init` and `*_sensor_param1` tables provide 8-byte I2C transactions for sensor setup.
- `reg_r()`, `reg_w1()`, and `reg_w()` wrap Sonix vendor USB control transfers through endpoint zero and share `gspca_dev->usb_buf`.
- `i2c_w1()`, `i2c_w8()`, `i2c_r()`, and `i2c_w_seq()` implement the Sonix bridge-mediated sensor I2C protocol.
- `sd_desc` registers the GSPCA callbacks: `config`, `init`, `init_controls`, `start`, `stopN`, `stop0`, `pkt_scan`, `dq_callback`, and optionally `int_pkt_scan`.
- `device_table` uses `BS()` and `BSF()` encoded `driver_info` values to select bridge, sensor, and flags per USB ID.

## Control Flow

Probe calls `sd_config()`, which decodes `id->driver_info`, selects CIF or VGA mode tables, initializes autogain and JPEG quality defaults, and initializes the deferred `qual_upd` work item. `sd_init()` validates the Sonix chip ID, performs sensor-specific probing where multiple sensors may share a USB ID, configures GPIO and audio-related state, and records the I2C address from the active sensor table.

`sd_init_controls()` creates brightness, contrast, saturation, red/blue balance, gamma, sharpness, optional illuminator, exposure, gain, autogain, flip, and power-line-frequency controls depending on the sensor. Related controls are clustered so red/blue balance and some PO2030N controls update coherently.

`sd_start()` builds a JPEG 4:2:2 header, powers and clocks the bridge/sensor, writes bridge defaults, runs the sensor initialization sequence, applies gamma/color/sharpness defaults, selects the mode-specific sensor parameter sequence, configures JPEG tables via `setjpegqual()`, enables video transfer, and clears packet statistics. `sd_stopN()` disables transfer and powers down or parks sensors with sensor-specific shutdown sequences. `sd_stop0()` flushes pending quality-update work outside the USB lock and then reacquires it.

`sd_pkt_scan()` runs at interrupt level. It searches for Sonix frame-end markers, adds a JPEG header at frame start, discards bad frames when the marker reports USB-full or when the preceding JPEG end marker is absent, updates average luminance from marker metadata for autogain, and adjusts JPEG quality based on packet fill rate. Quality changes are scheduled to `qual_upd()`, which writes quantization tables while holding `usb_lock`. `do_autogain()` runs from the dequeue callback and nudges exposure/gain based on the computed average luminance.

## Dependencies

- Linux USB core: `usb_control_msg()`, control pipes, `usb_driver`, suspend/resume hooks.
- GSPCA core: `struct gspca_dev`, `gspca_dev_probe()`, frame assembly, debug/error helpers, autogain helper, callback dispatch.
- V4L2 controls and pixel formats: `v4l2_ctrl_*`, `V4L2_CID_*`, JPEG pixel format metadata.
- JPEG helper header `jpeg.h`: `jpeg_define()`, `jpeg_set_qual()`, JPEG quantization offsets.
- Input subsystem when enabled: `input_report_key()` and `KEY_CAMERA` for interrupt button packets.
- Kernel workqueues, atomics, mutexes, and sleep helpers.

## Integration Points

The file integrates with GSPCA through `sd_desc` and with USB device matching through `device_table` plus `MODULE_DEVICE_TABLE`. It exports no cross-file API; all hardware behavior is internal to the subdriver. Userspace sees the integration through V4L2 formats, V4L2 controls, optional input key events, and standard USB camera module binding.

The sensor-specific probe paths are important integration boundaries. Some USB IDs are ambiguous, and `sd_init()` may refine `sd->sensor` after I2C reads. The `.priv` mode values in `vga_mode` and `cif_mode` feed directly into register `0x18` and clock choices in `sd_start()`.

## Risks

- The driver has many hard-coded register tables and heuristic comments; changing table ordering or mode `.priv` values can silently break individual camera variants.
- `sd_pkt_scan()` assumes at most one frame marker per packet and has special handling for split markers, so malformed or unexpected packet layouts risk frame corruption.
- `setjpegqual()` sends USB control messages directly and is invoked from deferred work; locking via `usb_lock` is essential because it reuses `usb_buf` and `usb_err`.
- Autogain depends on marker metadata offsets and sensor-specific exposure ranges; incorrect sensor detection or register interpretation can produce unstable brightness.
- Several probe comments indicate ambiguous or incomplete sensor knowledge, especially shared IDs and disabled/commented IDs.

## Test and Build Signals

- Build signal: this file depends on `gspca.h`, `jpeg.h`, V4L2, USB, and optionally input support; a useful compile target is the GSPCA media USB driver set with this module enabled.
- Static review signal: verify every USB ID's encoded bridge/sensor value remains valid for `sn_tb[]` and `sensor_init[]` indexing.
- Runtime signal: successful probe should log the Sonix chip ID and, for ambiguous sensors, sensor-detection messages.
- Streaming signal: userspace should receive valid JPEG frames at the advertised modes, controls should return no USB error while streaming, and frame discard/quality adjustment should not loop continuously under normal USB bandwidth.
- Power-management signal: suspend/resume should re-run `sd_init()` and `sd_start()` without leaving deferred quality work active after streamoff/disconnect.
