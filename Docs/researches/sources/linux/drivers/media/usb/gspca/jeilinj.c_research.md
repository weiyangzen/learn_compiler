# Research: sources/linux/drivers/media/usb/gspca/jeilinj.c

## Purpose
This file implements a gspca bulk subdriver for Jeilin dual-mode cameras that send raw JPEG entropy data in fixed-size blocks. It supports Sakar 57379 and Sportscam DV15 variants, with more controls and JPEG compression integration for the Sportscam path.

## Important APIs/Data Structures
`struct sd` stores block count, device type, JPEG quality controls, and a generated JPEG header buffer. `struct jlj_command` models two-byte camera commands with optional acknowledgments and delays. `jlj_mode` lists 320x240 and 640x480 JPEG modes. The file uses `jpeg_define()` and `jpeg_set_qual()` from `jpeg.h` to prepend headers.

## Control Flow
`sd_config()` selects bulk mode with one 0x200-byte URB and stores the camera type. `sd_start()` builds a JPEG header for the selected mode and runs `jlj_start()`, which replays start commands and applies quality/frequency settings. `sd_pkt_scan()` requires full 0x200-byte blocks, detects a frame header marker, initializes `blocks_left`, prepends the JPEG header, strips the frame header from block zero, and marks the final block as `LAST_PACKET`. `sd_stopN()` drains remaining blocks until JPEG EOI is observed, then sends stop commands.

## Dependencies
The driver depends on gspca bulk packet dispatch, `jpeg.h` header generation, V4L2 controls, and synchronous USB bulk commands on endpoints 3 and 0x84 plus data endpoint managed by gspca. It uses `gspca_dev->usb_err` to short-circuit command sequences.

## Integration Points
USB IDs `0979:0280` and `0979:0270` select different `sd_desc` instances. Sportscam exposes controls for power-line frequency, RGB balances, autogain, and JPEG compression quality, plus legacy `VIDIOC_G/S_JPEGCOMP` hooks. Both variants use `gspca_frame_add()` for frame delivery.

## Risks
`((u32 *)data)[0]` assumes aligned access to packet data. Stop drains indefinitely until an EOI marker is found, so bad hardware behavior could delay streamoff. Block counts come from camera data and are trusted. The Sakar descriptor lacks control initialization and JPEG compression hooks, so behavior differs by USB id despite shared code.

## Test/Build Signals
Build should validate `jpeg.h` integration and both descriptors. Runtime tests should check both USB IDs, frame block counting at both resolutions, Sportscam controls while streaming, JPEG header quality changes, clean stop after EOI drain, and no frame overflow with maximum block counts.
