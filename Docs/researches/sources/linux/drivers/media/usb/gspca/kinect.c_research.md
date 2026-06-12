# Research: sources/linux/drivers/media/usb/gspca/kinect.c

## Purpose
This file implements a gspca driver for Microsoft Kinect sensor camera interfaces. It supports normal video/IR formats by default and a module-parameter-selected depth mode, with stream control performed through Kinect-specific vendor commands.

## Important APIs/Data Structures
`struct pkt_hdr` describes stream packet headers, while `struct cam_hdr` describes control command and reply headers. `struct sd` embeds `gspca_dev`, tracks a command tag, stream flag, and fixed command buffers. Mode tables expose Bayer, UYVY, and packed 10-bit depth/IR formats with `priv` flags for resolution, pixel format, and frame rate.

## Control Flow
`sd_probe()` selects either the video or depth descriptor based on module parameter `depth_mode`. Config sets `stream_flag`, mode table, and explicit transfer endpoint `0x81` for video or `0x82` for depth. Stream start writes Kinect registers for selected format/resolution/fps and opens the relevant stream. `sd_pkt_scan()` validates `RB` stream packet magic, strips the header, and maps stream flags to `FIRST_PACKET`, `INTER_PACKET`, or `LAST_PACKET`.

## Dependencies
The file depends on gspca isochronous transfer handling, USB vendor control messages, endian helpers for command headers, V4L2 pixel formats including `Y10BPACK`, and Kinect firmware register semantics derived from OpenKinect/libfreenect analysis.

## Integration Points
The USB table matches `045e:02ae` and `045e:02bf`. The gspca core handles video registration, transfer setup, and PM callbacks. `send_cmd()` is the local integration layer between V4L2 stream state and Kinect control protocol.

## Risks
`send_cmd()` loops while reads return zero length and can spin until a nonzero result. It returns `-1` for several protocol errors instead of specific errno values. Video start contains a firmware workaround that briefly starts/stops depth for some modes. `sd_pkt_scan()` only checks `len < 12` even though `sizeof(struct pkt_hdr)` should be the true header requirement.

## Test/Build Signals
Build should validate both descriptors and module parameter support. Runtime tests should check video and depth module modes, each advertised pixel format, endpoint selection, correct command tag sequencing, stream packet magic warnings, and clean stream reset on stop/suspend/resume.
