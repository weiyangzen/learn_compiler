# Research: sources/linux/drivers/media/usb/gspca/sonixb.c

## Purpose
`sonixb.c` is the gspca subdriver for older Sonix SN9C101/SN9C102/SN9C103 bridge cameras, generally producing Bayer or SN9C10X-compressed video. It supports several image sensors, initializes bridge and sensor tables, exposes sensor-dependent brightness/gain/exposure/frequency controls, parses Sonix frame headers, performs autogain/autoexposure, and reports camera-button interrupts when available.

## Important APIs and Data Structures
- `struct sd` embeds `gspca_dev` and stores brightness/frequency controls, luminance and autogain state, partial frame-header parsing state, bridge type, sensor type, and cached sensor register `reg11`.
- Bridge constants distinguish SN9C101/102 from SN9C103. Sensor constants cover HV7131D/R, OV6650, OV7630, PAS106, PAS202, TAS5110C/D, and TAS5130CXX.
- `struct sensor_data` maps each sensor to a bridge init table, sensor init vector, flags such as `F_SIF`, and sensor I2C address.
- `vga_mode[]` and `sif_mode[]` advertise raw `V4L2_PIX_FMT_SBGGR8` and compressed `V4L2_PIX_FMT_SN9C10X` modes. `.priv` encodes scale plus `MODE_RAW` and `MODE_REDUCED_SIF`.
- `reg_r()` and `reg_w()` wrap bridge USB control transfers. `i2c_w()` and `i2c_w_vector()` send 8-byte sensor transactions through bridge registers.
- Control setters `setbrightness()`, `setgain()`, `setexposure()`, and `setfreq()` contain sensor-specific programming paths.
- `find_sof()` parses Sonix frame headers and preserves header bytes used by `sd_pkt_scan()` for luminance extraction.
- `sd_desc` integrates config/init/control/start/stop/packet/dequeue and optional interrupt callbacks with gspca.

## Control Flow
`sd_config()` first reads bridge register `0x00` and requires value `0x10`. It decodes sensor and bridge from USB-ID `driver_info`, selects VGA or SIF mode tables from `sensor_data[]`, and sets `cam->npkt = 36`.

`sd_init()` writes register `0x01` with a stop value to disable streaming and turn off the LED. `sd_init_controls()` creates brightness for supported sensors, chooses sensor-dependent gain and exposure ranges, optionally creates autogain and power-line-frequency controls, and clusters autogain with exposure/gain.

`sd_start()` copies a sensor-specific bridge template into a local register image, applies mode scale and raw/compressed choices, sets bridge gain defaults, configures autoexposure windows and gamma table, handles bridge/sensor quirks, writes bridge registers, sends the sensor init vector, applies mode-specific sensor setup, programs size/start/compression/exposure-window registers, then applies current gain, brightness, exposure, and frequency controls. It resets frame-drop/autogain/luminance state before returning.

`sd_s_ctrl()` resets gain/exposure defaults when autogain is newly enabled, then writes brightness, exposure/gain cluster values, or power-line frequency while streaming.

`find_sof()` scans for the fixed `ff ff 00 c4 c4 96` synchronization pattern and then reads either a 12-byte or 18-byte full header depending on bridge type. `sd_pkt_scan()` trims data before the new SOF as the previous frame, caps raw payload to the expected image size, extracts average luminance from saved header bytes, drops frames when exposure changes produce transient zero luminance, completes the previous frame, and starts the next frame at the SOF payload.

`do_autogain()` runs after dequeued frames. It chooses luminance targets based on SIF versus VGA sensors and optional brightness, then calls either coarse or full gspca exposure/gain autogain helpers depending on exposure range.

## Dependencies
- gspca core for USB buffer/error storage, frame assembly, V4L2 controls, autogain helpers, input reporting, and driver lifecycle hooks.
- Linux USB control API for bridge reads/writes.
- Optional Linux input subsystem for `KEY_CAMERA`.
- Userspace/libv4l support for `V4L2_PIX_FMT_SN9C10X` compressed streams and raw Bayer conversion.

## Integration Points
- `SB(sensor, bridge)` packs sensor and bridge metadata into each USB ID entry.
- `sensor_data[]` is the main integration table binding mode selection, bridge init bytes, sensor init vectors, and I2C addresses.
- SIF sensors use `sif_mode[]`, while VGA sensors use `vga_mode[]`; reduced-SIF modes emulate VGA sizes by adjusting start and size registers.
- `sd_pkt_scan()` provides luminance to gspca autogain and frame boundaries to the core frame queue.
- Optional interrupt packets of one byte equal to `1` are translated to `KEY_CAMERA`.

## Risks
- Many register values are reverse-engineered and comments mark several paths as FIXME/TESTME, especially bridge-specific OV7630/PAS202/TAS5130 behavior.
- Sensor-specific exposure programming is complex and mixes frame-rate and partial-frame exposure; incorrect range mapping can destabilize video.
- SOF parsing stores only bytes after the sync marker in `sd->header`; luminance offsets differ between bridge families.
- Zero luminance can mean a real dark scene or an exposure-change artifact, so the frame-drop heuristic is imperfect.
- Raw mode truncates garbage after the expected image size, so incorrect `sizeimage` metadata would corrupt frame assembly.
- I2C timeout handling sets `usb_err`, which can stop later setup writes and make one failed sensor transaction cascade.

## Test and Build Signals
- Build signal: compile with gspca, V4L2 controls, USB, and optional input support.
- Probe signal: register `0x00` must read `0x10`; supported USB IDs should decode into valid sensor/bridge pairs.
- Start signal: bridge template writes, sensor init vectors, and sensor-specific setup should finish with `usb_err == 0`.
- Mode signal: raw Bayer modes should cap frames at `sizeimage`; compressed modes should expose `V4L2_PIX_FMT_SN9C10X` sizes.
- Control signal: gain/exposure ranges should match the selected sensor; autogain should update only after valid luminance and ignore configured frames after changes.
- Packet signal: SOF parsing should complete frames and extract luminance correctly for both 12-byte and 18-byte headers.
