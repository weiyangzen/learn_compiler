# Research: sources/linux/drivers/media/usb/gspca/konica.c

## Purpose
This file implements a gspca subdriver for USB webcams using the Konica chipset, notably the Intel YC76 camera. It supports Konica-specific YUV420-like frame data and a custom two-endpoint isochronous receive path.

## Important APIs/Data Structures
`struct sd` embeds `gspca_dev`, tracks the last data URB, and stores snapshot button state. `vga_mode` lists 160x120, 176x144, and 320x240 `V4L2_PIX_FMT_KONICA420` modes with mode register values in `priv`. Register helpers `reg_w()` and `reg_r()` wrap vendor control messages. `sd_isoc_irq()` is the custom URB completion handler.

## Control Flow
`sd_config()` sets modes and marks `cam.no_urb_create = 1`, because the driver creates its own paired URBs. `sd_init()` waits about six seconds for the device to boot and polls register `0x10` until ready. `sd_start()` programs the selected mode, turns streaming on, and creates four URBs split between data endpoint `0x82` and status endpoint `0x81`. `sd_isoc_irq()` pairs data and status URBs by `start_frame`, uses status bytes for frame boundaries, packet drops, and button state, then resubmits both URBs.

## Dependencies
The driver depends on gspca registration and frame assembly but bypasses core URB creation. It uses USB isochronous APIs directly, V4L2 controls, and optional input reporting through `CONFIG_INPUT`.

## Integration Points
The USB table matches `04c8:0720`. Controls for brightness, contrast, saturation, white balance temperature, and sharpness temporarily stop and restart the stream around register writes. The `other_input` flag asks the gspca core to create an input device even though there is no interrupt endpoint packet scanner.

## Risks
The custom two-endpoint URB pairing is sensitive to lost URBs and start-frame mismatches. Initialization has a long mandatory boot delay. Control changes toggle streaming and may disrupt frames. The driver does not provide `pkt_scan`; frame parsing is entirely inside the custom completion handler, so core packet assumptions do not apply.

## Test/Build Signals
Build should validate optional input code and `MAX_NURBS >= 4`. Runtime checks should include boot polling, all three modes, paired endpoint synchronization, snapshot key press/release reporting, control writes during streaming, and clean teardown of custom URBs on streamoff/disconnect.
