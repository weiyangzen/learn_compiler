# Research: sources/linux/drivers/media/usb/gspca/dtcs033.c

## Purpose
This file implements the gspca subdriver for the Scopium DTCS033 astro-camera, USB id `0547:7303`. It exposes a 640x480 raw image stream over bulk USB, with both `V4L2_PIX_FMT_GREY` and `V4L2_PIX_FMT_SRGGB8` views of the same sensor-sized data.

## Important APIs/Data Structures
The private `struct sd` embeds `struct gspca_dev` first and stores clustered V4L2 exposure and gain controls. `struct dtcs033_usb_requests` describes vendor control requests used by `reg_reqs()`. The `dtcs033_mode` table defines the two V4L2 formats, while `sd_desc` wires config, init, start, stop, packet scan, and control initialization into the gspca core.

## Control Flow
Probe enters `sd_probe()`, which calls `gspca_dev_probe()` with `sd_desc`. `sd_config()` selects bulk mode with one URB and a `640 * 512` transfer size. `dtcs033_start()` replays a long captured vendor-request initialization table; `dtcs033_stopN()` sends a short stop table. `dtcs033_pkt_scan()` accepts only full `640 * 512` bulk packets, drops the first and last 16 lines, and emits a complete frame with `FIRST_PACKET`, one payload `INTER_PACKET`, and `LAST_PACKET`.

## Dependencies
The driver depends on the gspca core, V4L2 controls, USB control transfers, and the common `usb_buf` owned by `struct gspca_dev`. It uses standard kernel USB request macros and gspca frame assembly.

## Integration Points
Integration is through `module_usb_driver()`, the USB device table, `gspca_dev_probe()`, `gspca_disconnect()`, and optional PM callbacks. Runtime controls call `dtcs033_setexposure()` only while streaming, so the hardware is updated through gspca's `v4l2_ctrl_handler_setup()` during stream start.

## Risks
The USB setup tables are opaque captured values, so regressions are hard to reason about without hardware. `reg_rw()` always uses the receive control pipe even for output requests, which is unusual and worth preserving only if verified against the device. Packet scanning assumes exact fixed-size transfers and discards everything else. Exposure and gain encoding has narrow documented ranges and integer arithmetic that should not be widened casually.

## Test/Build Signals
Build coverage comes from enabling the DTCS033 gspca subdriver in the kernel media tree. Useful runtime signals are successful probe of `0547:7303`, no `usb_control_msg error` logs during start/stop/control updates, stable bulk packet length `327680`, and V4L2 capture producing `307200` byte frames for both GREY and SRGGB8 formats.
