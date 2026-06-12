# Research: sources/linux/drivers/media/usb/gspca/spca505.c

## Purpose

`spca505.c` is the GSPCA subdriver for SPCA505-based USB cameras, including Intel PC Camera Pro and Creative NX Ultra variants. It initializes bridge and CCD register tables, exposes raw `V4L2_PIX_FMT_SPCA505` modes, starts and stops the ISO packet machine, and scans SPCA50X-style packet headers into raw frames.

## Important APIs and Data Structures

- `struct sd` embeds `struct gspca_dev` and stores a two-value subtype: `IntelPCCameraPro` or `Nxultra`.
- `vga_mode` exposes 160x120, 176x144, 320x240, 352x288, and 640x480 raw SPCA505 modes. Intel PC Camera Pro omits the last mode by reducing `nmodes`.
- `SPCA50X_*` register constants name USB, global, reset, and compression registers used by the bridge.
- `spca505_init_data`, `spca505_open_data_ccd`, `spca505b_init_data`, and `spca505b_open_data_ccd` are zero-terminated initialization vectors for base and NX Ultra hardware.
- `reg_write()` and `reg_read()` wrap vendor USB control writes and two-byte reads.
- `write_vector()` applies register triples until a zero request byte.
- `setbrightness()` maps V4L2 brightness into two bridge registers by inverting and splitting the value.

## Control Flow

`sd_config()` selects the raw mode table, stores the subtype, and hides 640x480 for Intel PC Camera Pro. `sd_init()` writes either the NX Ultra initialization vector or the base SPCA505 vector.

`sd_start()` writes the subtype-specific CCD open vector, verifies register `0x06:0x16` returns `0x0101`, writes a follow-up register, clears the USB control register to avoid one-shot streaming behavior after module load, maps the selected mode `.priv` through `mode_tb`, writes compression/hold registers, and enables the ISO packet machine with `SPCA50X_CUSB_ENABLE`.

`sd_stopN()` disables the ISO packet machine. `sd_stop0()` performs additional reset or power-control writes if the device is still present. `sd_pkt_scan()` uses `data[0]`: `0` starts a new frame after skipping the 10-byte header, `0xff` drops the packet, and all other packets append payload after one leading byte.

`sd_init_controls()` creates only brightness. `sd_s_ctrl()` applies brightness while streaming.

## Dependencies

- GSPCA core for probing, mode publication, packet assembly, control handler registration, and suspend/resume glue.
- Linux USB core for vendor control transfers.
- V4L2 for custom raw SPCA505 format and brightness control.
- Kernel error logging and module USB-driver macros.

## Integration Points

The USB ID table maps Creative NX Ultra and Intel PC Camera Pro IDs to the subtype used by init/start selection. The file integrates with GSPCA through `sd_desc`; userspace receives `V4L2_PIX_FMT_SPCA505` frames and a brightness control. The packet scanner shares the SPCA50X header style with `spca506.c`.

## Risks

- `write_vector()` termination depends on request byte zero, so register triples with request zero cannot appear in these tables.
- `sd_start()` logs but does not fail if the post-vector register check returns a non-`0x0101` value.
- Packet scanner assumes sufficient packet length for header skipping and does not set discard state for `0xff` packets.
- Brightness mapping is inverted and split into high/low pieces; off-by-one or range changes would alter hardware behavior visibly.
- Mode table `.priv` values must remain aligned with `mode_tb`.

## Test and Build Signals

- Build signal: compile with GSPCA and SPCA505 pixel format support.
- Probe signal: Intel PC Camera Pro should expose four modes; NX Ultra should expose all five.
- Start signal: register `0x06:0x16` should read as `0x0101` after the open vector, and ISO enable should return success.
- Streaming signal: start packets should produce raw frames at the selected dimensions with no one-shot stream failure after stop/start.
- Control signal: brightness writes should affect streaming video and complete without USB write errors.
