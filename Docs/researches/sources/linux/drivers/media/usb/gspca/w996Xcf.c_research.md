# Research: sources/linux/drivers/media/usb/gspca/w996Xcf.c

## Purpose

`w996Xcf.c` implements W9967CF/W9968CF bridge support for the GSPCA OV519 driver. It is not a standalone module; the file is included by `ov519.c` so it can reuse the OV sensor support already present there.

The code programs bridge registers, bit-bangs or fast-writes sensor I2C commands, configures SDRAM and JPEG buffers, sets crop and scaling state, uploads JPEG quantization tables, and parses UYVY or planar JPEG frame data.

## Important APIs/Data Structures

The file assumes `struct sd` and helpers from the including `ov519.c`. It directly uses fields such as `sd->gspca_dev`, `sd->sensor_addr`, `sd->jpeg_hdr`, `sd->sif`, `sd->sensor`, `sd->freq`, `sd->jpegqual`, `sd->sensor_width`, `sd->sensor_height`, and `sd->stopped`.

`w9968cf_vga_mode` advertises 160x120 and 176x144 as UYVY, and 320x240, 352x288, and 640x480 as JPEG. JPEG modes use the driver-built JPEG header and bridge compression path.

`Y_QUANTABLE` and `UV_QUANTABLE` point into `sd->jpeg_hdr` at JPEG quantization table offsets. `W9968CF_I2C_BUS_DELAY` controls small delays between serial bus transitions.

Low-level bridge access uses a forward-declared `reg_w(struct sd *sd, u16 index, u16 value)` supplied by the including file. `w9968cf_write_fsb()`, `w9968cf_write_sb()`, and `w9968cf_read_sb()` perform vendor USB control transfers for fast serial bus and serial bus register access.

I2C helpers include start/stop, byte read/write, ACK/NACK routines, `w9968cf_i2c_w()`, and `w9968cf_i2c_r()`. Higher-level bridge operations are `w9968cf_configure()`, `w9968cf_init()`, `w9968cf_set_crop_window()`, `w9968cf_mode_init_regs()`, `w9968cf_stop0()`, and `w9968cf_pkt_scan()`.

## Control Flow

The including OV519 code is expected to call `w9968cf_configure()` to reset and put the bridge into serial bus mode. `w9968cf_init()` powers the bridge, sets SDRAM timing, lays out Y/U/V double buffers and JPEG stream buffers, and disables test or scaling registers.

Sensor writes use `w9968cf_i2c_w()`, which encodes the sensor address, subregister, and value into fast serial bus word patterns and sends them through `w9968cf_write_fsb()`. Sensor reads use `w9968cf_i2c_r()`, temporarily disable fast serial bus data control, bit-bang an SMBus write-subaddress/read-byte transaction, send NACK, and re-enable fast serial bus mode.

`w9968cf_mode_init_regs()` is the main per-mode setup. It calls `w9968cf_set_crop_window()`, writes output dimensions, configures JPEG dimensions, selects strides for JPEG or UYVY modes, resets the bridge, writes raw transfer size, and for JPEG modes rebuilds the JPEG header with `jpeg_define()`, applies quality with `jpeg_set_qual()`, uploads quantization tables, and grabs the JPEG quality control. It then programs video capture control for polarities, YUV format, double buffering or JPEG mode, and capture enable.

`w9968cf_set_crop_window()` chooses maximum sensor dimensions from SIF/VGA mode, applies OV7620 frequency-dependent starting offsets, computes integer fixed-point scaling to preserve aspect ratio, stores sensor dimensions, and writes crop window registers.

`w9968cf_stop0()` releases the JPEG quality control, disables the JPEG encoder, and stops video capture. `w9968cf_pkt_scan()` handles stream framing: JPEG mode detects SOI markers, injects the driver's JPEG header, strips the bridge's SOI bytes, and appends packet data; UYVY mode uses GSPCA's `empty_packet` flag to close and start frames.

## Dependencies

This file depends on its includer for `struct sd`, `reg_w()`, sensor constants such as `SEN_OV7620`, the selected mode index, JPEG helpers and constants, and V4L2 controls. It also depends on Linux USB control messages, GSPCA frame assembly, `udelay()`, `memcpy()`, and JPEG header utilities.

Hardware dependencies are strong: register indices, SDRAM layout, serial bus bit meanings, and the bridge's planar JPEG format are all embedded in magic values.

## Integration Points

The primary integration point is textual inclusion into `ov519.c`; the functions are `static` and share the includer's private type and helpers. This means compile correctness and behavior depend on include order and matching field names.

JPEG integration crosses into the common GSPCA JPEG helpers. `w9968cf_mode_init_regs()` updates `sd->jpeg_hdr`, uploads quantization values into bridge registers, and grabs `sd->jpegqual` while JPEG streaming is active.

Frame integration uses `gspca_frame_add()`. In JPEG mode, the bridge emits planar JPEG segments without a complete standard header, so the parser injects `sd->jpeg_hdr` at every SOI boundary.

Sensor integration is shared with the OV519 path. The helper's I2C routines provide bridge-specific sensor read/write transport while the including driver owns sensor selection and control policy.

## Risks

Because this is included C rather than a standalone compilation unit, changes can break silently if `ov519.c` private fields or helper signatures change. The forward declaration for `reg_w()` is a tight coupling point.

The I2C implementation mixes fast serial bus pattern generation and SMBus bit-banging. Timing is guarded by `udelay(150)` and `W9968CF_I2C_BUS_DELAY`; removing or shortening delays can regress xHCI or bridge reliability.

USB errors are latched in `sd->gspca_dev.usb_err`, and most helpers return early once set. Callers must clear and check that field appropriately or later operations will be skipped.

Crop calculations use fixed-point integer arithmetic and sensor-specific offsets. OV7620 depends on the frequency control's current value and intentionally avoids `v4l2_ctrl_g_ctrl()` because the caller may hold the control lock.

JPEG framing is unusual because the bridge sends planar JPEG data. Incorrect header generation, quality-table upload, SOI stripping, or empty-packet handling can produce invalid files while USB transfers still appear successful.

## Test/Build Signals

Build testing must compile the including OV519 GSPCA driver with this file included. Useful signals are no type drift for `struct sd`, valid JPEG helper references, and no warnings around pointer casts to `u16 *` on `usb_buf`.

Runtime tests need W9967CF/W9968CF hardware across both raw UYVY and JPEG modes. Important signals are successful bridge reset, sensor I2C reads and writes, stable streaming on xHCI hosts, correct crop and aspect ratio per resolution, valid JPEG decode for compressed modes, and frame boundary correctness in raw modes using empty packets.

Control tests should verify JPEG quality grabbing and release across stream start/stop, and frequency-dependent OV7620 crop behavior if that sensor path is available.
