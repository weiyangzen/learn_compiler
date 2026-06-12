# Research: sources/linux/drivers/media/usb/gspca/spca501.c

## Purpose

`spca501.c` is the GSPCA subdriver for SPCA501-based USB cameras. Unlike the JPEG-focused SPCA500 driver, it exposes raw `V4L2_PIX_FMT_SPCA501` frames, initializes several SPCA501 and SPCA501C camera variants through large vendor-register tables, controls basic image parameters, and scans packet headers into raw frame buffers.

## Important APIs and Data Structures

- `struct sd` embeds `struct gspca_dev`, stores cached image-control defaults, and records a subtype selected from USB `driver_info`.
- Subtypes cover Arowana 300K CMOS, Intel Create and Share, Kodak DVC325, an unknown Ori camera, Smile International, ThreeCom HomeConnect Lite, and ViewQuest M318B.
- `vga_mode` publishes 160x120, 320x240, and 640x480 raw SPCA501 modes. The `.priv` values map to bridge resolution programming.
- `SPCA501_OFFSET_*` constants document the packet header, with payload beginning at offset 8 for start-of-frame packets.
- `SPCA501_PROP_*` macros decode compression/snapshot fields, although the scanner mostly uses only the first header byte.
- `spca501_open_data`, `spca501_init_data`, `spca501_3com_open_data`, `spca501c_arowana_*`, and `spca501c_mysterious_*` are subtype-specific USB register vectors.
- `reg_write()` wraps vendor USB writes; `write_vector()` applies zero-terminated register tables.
- Control setters write CCDSP or control registers for brightness, contrast, saturation, blue balance, and red balance.

## Control Flow

`sd_config()` selects the shared raw mode table and stores the subtype. `sd_init()` chooses an initialization vector by subtype: Arowana/Smile use SPCA501C Arowana data, the unknown Ori subtype uses a special open vector at init time, and all other subtypes use generic SPCA501 defaults.

`sd_start()` writes a subtype-specific open vector, then programs the ISO packet machine and resolution. The selected V4L2 mode `.priv` value drives register `0x07`: `0x004a` for 640x480, `0x104a` for 320x240, and `0x204a` for 160x120. It then enables capture through control register `0x01`.

`sd_stopN()` disables the ISO packet machine. `sd_stop0()` writes an additional control value when the device is still present, covering streamoff with alternate setting zero and disconnect cleanup.

`sd_pkt_scan()` uses `data[0]` as the packet type. `0` ends the previous frame, skips the 8-byte start header, and starts a new frame. `0xff` is dropped. All other packets skip one byte and append raw payload as an intermediate packet.

`sd_init_controls()` creates five V4L2 controls. `sd_s_ctrl()` applies them only while streaming.

## Dependencies

- GSPCA core for `gspca_dev_probe()`, mode publication, controls, frame assembly, and module lifecycle.
- Linux USB core for endpoint-zero vendor writes.
- V4L2 for custom SPCA501 pixel format metadata and standard controls.
- Kernel USB power-management callbacks through GSPCA suspend/resume hooks.

## Integration Points

The USB ID table maps each product to the subtype that drives both init-time and start-time vectors. The file integrates with GSPCA via `sd_desc` and exposes the custom raw SPCA501 pixel format rather than generating JPEG headers. Userspace or a decoding layer must understand `V4L2_PIX_FMT_SPCA501`.

The mode `.priv` values are direct hardware protocol values. Packet offset constants form the contract between bridge packet layout and GSPCA frame assembly.

## Risks

- A `USB_DEVICE(0x0000, 0x0000)` entry exists for the unknown camera subtype; such placeholder IDs are suspicious and should not bind real hardware unless intended.
- `sd_start()` ignores return values from several `write_vector()` calls, so setup failures can proceed into streaming.
- Packet scanner assumes `len` is large enough to read `data[0]` and skip fixed offsets.
- The raw SPCA501 format creates compatibility risk for userspace that expects standard RGB/YUV/JPEG formats.
- Large magic register tables are subtype-sensitive and hard to audit without hardware.

## Test and Build Signals

- Build signal: compile with GSPCA and custom SPCA501 pixel format definitions available from the media tree.
- Probe signal: USB IDs should select the expected subtype and expose exactly three raw modes.
- Init/start signal: subtype-specific vector writes should complete without logged register errors.
- Streaming signal: start-of-frame packets should produce raw frames with expected dimensions and no repeated packet drops.
- Control signal: brightness, contrast, saturation, red balance, and blue balance controls should write the expected registers while streaming.
