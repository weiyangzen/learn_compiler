# Research: sources/linux/drivers/media/usb/gspca/mars.c

## Purpose
Implements the GSPCA Mars MR97311A USB camera driver for USB ID `093a:050f`, producing JPEG frames and exposing simple image and illuminator controls.

## Important APIs/Data Structures
`struct sd` embeds `struct gspca_dev`, V4L2 controls for brightness, saturation, sharpness, gamma, top/bottom illuminators, and a cached JPEG header. `vga_mode` exposes 320x240 and 640x480 `V4L2_PIX_FMT_JPEG` modes. USB helpers `reg_w` and `mi_w` write bulk commands to endpoint 4. Control helpers write specific device registers for brightness, color, gamma, sharpness, and illuminators.

## Control Flow
Probe registers `sd_desc`. Config assigns the JPEG mode table. Start builds a JPEG header with quality 50, writes MR97113/MR97311 bridge registers, initializes the MI sensor from `mi_data`, enables isochronous transfer, and applies illuminator state. Stop turns off illuminators if needed, waits briefly, then disables streaming. Packet scan searches for a Mars-specific JPEG frame marker, closes the old frame, injects the cached JPEG header as the first packet, and appends the remaining payload.

## Dependencies
Includes `gspca.h` and `jpeg.h`. It depends on GSPCA frame assembly, V4L2 control handlers, USB bulk messages, and JPEG helper functions `jpeg_define` and `jpeg_set_qual`.

## Integration Points
`sd_desc` integrates config/init/controls/start/stop/packet scan with GSPCA. The illuminator controls are clustered so only one top/bottom light is active; this is enforced in `mars_s_ctrl` even before streaming.

## Risks
`reg_w` stores the first USB error in `gspca_dev->usb_err`; subsequent writes become no-ops, so a single early failure can suppress later setup. Packet scanning assumes a specific marker and skips 16 bytes after it; malformed packets could produce frame truncation. Illuminator stop depends on control state rather than hardware readback.

## Test/Build Signals
Build validates JPEG helper availability and V4L2 illuminator IDs. Runtime signals include successful bulk writes, valid JPEG output at both modes, mutually exclusive illuminator control behavior, and correct frame marker detection without corrupted JPEG headers.
