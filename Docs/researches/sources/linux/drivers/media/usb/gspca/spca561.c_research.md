# Research: sources/linux/drivers/media/usb/gspca/spca561.c

## Purpose
`spca561.c` is a gspca subdriver for Sunplus SPCA561 USB cameras. It supports two chip revisions, `Rev012A` and `Rev072A`, with different pixel formats, initialization scripts, control sets, and start sequences.

## Important APIs and Data Structures
The private `struct sd` embeds `struct gspca_dev`, V4L2 control pointers, revision state, `expo12a`, and an autogain countdown. `sif_012a_mode` and `sif_072a_mode` describe SIF/VGA-like modes; revision 012a uses compressed `V4L2_PIX_FMT_SPCA561` for larger modes, while revision 072a advertises raw Bayer `V4L2_PIX_FMT_SGBRG8`.

Important helpers include `reg_w_val`, `reg_r`, `reg_w_buf`, `i2c_write`, `i2c_read`, `sensor_mapwrite`, `write_sensor_72a`, `setbrightness`, `setwhite`, `setexposure`, `setgain`, `setautogain`, `do_autogain`, and `sd_pkt_scan`. Two `sd_desc` instances select revision-specific callbacks.

## Control Flow
Probe enters `sd_probe`, which chooses `sd_desc_12a` or `sd_desc_72a` from `id->driver_info`. `sd_config` verifies the device-reported vendor/product IDs, sets full-bandwidth mode, chooses the mode table, and records the chip revision. Resume/probe init then runs either `init_161rev12A` or the 072a reset and sensor register vectors.

Streaming starts through `sd_start_12a` or `sd_start_72a`. The 12a path selects compressed/raw mode, configures clocks, starts streaming, and turns the LED on. The 72a path resets and reinitializes sensor state, chooses a clock by mode, applies white balance/autogain settings, and enables streaming. `sd_stopN` disables streaming and LED or bridge state depending on revision. Packet scan treats a first byte of zero as a frame start, drops `0xff` empty packets, reports camera button input when enabled, skips raw headers, and forwards frame data with gspca packet markers.

## Dependencies
The file depends on `gspca.h`, Linux USB control messaging, optional `linux/input.h`, V4L2 controls, and gspca frame assembly. It does not include a separate sensor header; sensor and bridge programming is encoded as local register tables.

## Integration Points
Integration with gspca is through `gspca_dev_probe`, `sd_desc_12a`, `sd_desc_72a`, `gspca_frame_add`, `dq_callback` for 072a autogain, and optional input reporting via `KEY_CAMERA`. USB IDs map directly to chip revisions through `device_table`.

## Risks
The driver contains many magic register tables and reverse-engineered timing values. USB helper functions often log failures but do not consistently propagate them through `gspca_dev->usb_err`. Autogain only handles `Rev072A`, relies on periodic dequeue callbacks, and reads live Bayer averages from bridge registers. Frame parsing assumes revision-specific header sizes and may discard or mis-frame data if firmware packet format differs. Some source lines show duplicated assignments or duplicated operations, which are notable maintenance risks.

## Test and Build Signals
Build coverage requires `CONFIG_USB_GSPCA_SPCA561` through the surrounding gspca Makefile/Kconfig, plus `CONFIG_INPUT` to exercise camera-button paths. Runtime signals are probe logs for vendor/product verification and chip revision, successful V4L2 control creation, stable streaming in all advertised modes, valid compressed/raw Bayer frame assembly, LED behavior on 12a start/stop, and autogain convergence on 72a.
