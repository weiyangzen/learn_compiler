# Research: sources/linux/drivers/media/usb/gspca/spca508.c

## Purpose

`spca508.c` is the GSPCA subdriver for SPCA508-based USB cameras such as Creative Vista, Hama USB Sightcam variants, Intel Easy PC Camera, Micro Innovation IC200, and ViewQuest VQ110. It applies subtype-specific register and sensor initialization vectors, exposes SIF-family raw SPCA508 modes, starts and stops video ISO transfer, scans packets into raw frames, and exposes a brightness-like control.

## Important APIs and Data Structures

- `struct sd` embeds `struct gspca_dev` and stores a subtype selected from `id->driver_info`.
- Subtype constants map USB IDs to initialization tables: `spca508_vista_init_data`, `spca508_sightcam_init_data`, `spca508_sightcam2_init_data`, `spca508cs110_init_data`, and `spca508_init_data`.
- `sif_mode` defines raw `V4L2_PIX_FMT_SPCA508` frame sizes; mode `.priv` values are written to register `0x8500`.
- `SPCA508_OFFSET_DATA` is 37, meaning start-of-frame packets have a larger header than the SPCA50X raw drivers.
- `reg_write()` and `reg_read()` wrap vendor USB transfers with request zero.
- `ssi_w()` sends one- or two-byte sensor writes through the bridge's synchronous serial interface registers `0x8800` through `0x8805` and polls busy status at `0x8803`.
- `write_vector()` interprets initialization rows: values with high-bit register markers are direct bridge writes or delays, and other rows are SSI sensor writes.

## Control Flow

`sd_config()` first reads bridge vendor/product and luminance registers for communication proof and debug logging. It publishes `sif_mode`, records the subtype, selects the subtype-specific initialization vector from a table, and writes it immediately.

`sd_init()` is a no-op because initialization was already done in `sd_config()`. `sd_start()` writes the selected mode `.priv` to `0x8500`, sets the clock register `0x8700` based on mode, and enables video ISO with drop-packet behavior through register `0x8112`. `sd_stopN()` disables video ISO while leaving drop-packet enabled.

`sd_pkt_scan()` treats `data[0] == 0` as start of frame, closes the previous frame, skips the 37-byte header, and starts a new raw frame. `0xff` packets are ignored, and all other packets skip one byte and append intermediate payload.

`sd_init_controls()` creates one brightness control. `sd_s_ctrl()` applies it while streaming by writing the same value to four registers `0x8651` through `0x8654`; the in-code comment notes this may actually behave like contrast.

## Dependencies

- GSPCA core for probing, mode publication, raw frame assembly, controls, and suspend/resume integration.
- Linux USB core for control transfers.
- V4L2 for custom SPCA508 pixel format and brightness control definitions.
- Kernel sleep helpers for vector delay rows and SSI busy polling.

## Integration Points

The USB ID table maps each product ID to a subtype, and that subtype determines the initialization vector used during `sd_config()`. GSPCA integration is through `sd_desc`. Userspace sees raw `V4L2_PIX_FMT_SPCA508` frames and a single brightness control.

The initialization vector interpreter is the key internal integration point between bridge-level registers and sensor-level SSI writes. The packet scanner's 37-byte start offset is the packet-layout contract with the GSPCA frame assembler.

## Risks

- Initialization happens in `sd_config()` rather than `sd_init()`, so resume behavior depends on whether GSPCA later calls enough setup to restore hardware state; `sd_init()` itself restores nothing.
- `write_vector()` uses `(*data)[1] != 0` as termination and overloaded high-bit markers, making table encoding errors easy.
- SSI writes have a fixed retry count and return `-1` on busy timeout rather than a specific errno.
- Packet scanning assumes sufficient packet lengths for the 37-byte header and one-byte continuation header.
- The brightness control may actually adjust contrast-like registers, so userspace naming and hardware effect can diverge.

## Test and Build Signals

- Build signal: compile with GSPCA and SPCA508 pixel format support.
- Probe signal: vendor/product debug reads should succeed, and subtype initialization vector writes should not hit SSI busy timeouts.
- Start signal: each mode should write the expected mode value to `0x8500` and clock value to `0x8700`.
- Streaming signal: start packets should assemble raw frames after skipping 37 bytes, with ignored `0xff` packets not corrupting frame state.
- Control signal: brightness writes should complete to all four `0x865x` registers while streaming.
