# Research: sources/linux/drivers/media/usb/gspca/vicam.c

## Purpose

`vicam.c` is a GSPCA subdriver for ViCam USB cameras. It uploads Intel HEX firmware, powers the camera, reads frames synchronously from a bulk endpoint in a workqueue, discards a fixed frame header, and exposes raw Bayer frames through V4L2.

The driver is intentionally small compared with many GSPCA subdrivers: it does not use GSPCA's normal isochronous packet scanner and instead owns a streaming work item that performs request-and-read cycles.

## Important APIs/Data Structures

`struct sd` embeds `struct gspca_dev` first and adds a `struct work_struct` used by `vicam_dostream()`.

`vicam_mode` advertises four SGRBG8 modes: 256x122, 256x200, 256x240, and 512x244. The comments document the camera's unusual sensor geometry and non-square pixel behavior.

`VICAM_FIRMWARE` names `vicam/firmware.fw`, and `MODULE_FIRMWARE()` declares the runtime firmware dependency. `HEADER_SIZE` is 64 bytes, matching the fixed header discarded from each captured frame.

USB helpers are `vicam_control_msg()` for vendor OUT control transfers, `vicam_set_camera_power()` for power sequencing, and `vicam_read_frame()` for preparing a 16-byte capture request and reading bulk data from endpoint `0x81`.

The GSPCA callback table `sd_desc` provides `.config`, `.init`, `.init_controls`, `.start`, and `.stop0`. There is no `.pkt_scan` callback because frame transfer happens in `vicam_dostream()`.

## Control Flow

`sd_probe()` registers the subdriver through `gspca_dev_probe()`. `sd_config()` marks the camera as bulk-transfer based, sets a small core bulk buffer because this driver allocates its own frame buffer, assigns the mode table, and initializes the work item.

`sd_init()` runs at probe and resume. It calls `request_ihex_firmware()`, allocates one page as a staging buffer, iterates firmware records with `ihex_next_binrec()`, copies each record into the staging buffer, and sends it with vendor request `0xff`. Oversized records are rejected with `-EINVAL`; allocation failure returns `-ENOMEM`.

`sd_start()` powers the device with `vicam_set_camera_power(gspca_dev, 1)` and schedules `vicam_dostream()`. The workqueue function allocates a frame-sized buffer including the 64-byte header, loops while the device is present and streaming, exits early when frozen under power management, requests a frame with current exposure and gain settings, and submits image payload to GSPCA with `FIRST_PACKET` and `LAST_PACKET`.

`vicam_read_frame()` builds the device request. It encodes gain, horizontal and vertical scaling, vertical start, and exposure behavior into the first 16 bytes of `gspca_dev->usb_buf`, sends request `0x51`, then reads exactly the expected frame size from endpoint `0x81`. A short bulk read is treated as `-EIO`.

`sd_stop0()` temporarily releases `usb_lock`, flushes the work item, reacquires the lock, and powers the camera off if still present. This lock choreography prevents deadlock because the work function also uses synchronous USB operations and locks around request-buffer use.

`sd_init_controls()` exposes plain exposure and gain controls directly on `gspca_dev->exposure` and `gspca_dev->gain`. There is no custom `.s_ctrl`; values are sampled by `vicam_read_frame()` for each capture request.

## Dependencies

The driver includes workqueue, slab allocation, firmware, Intel HEX firmware parsing, and `gspca.h`. It depends on the Linux firmware loader, the ihex parser, USB control and bulk messaging, GSPCA frame submission, and V4L2 control storage.

The camera protocol depends on vendor OUT requests `0x50`, `0x55`, `0x51`, and `0xff`, plus bulk IN endpoint `0x81`. Firmware must be available as `vicam/firmware.fw`.

## Integration Points

`device_table` binds USB ids `04c1:009d` and `0602:1001`. `sd_driver` integrates with GSPCA disconnect and optional suspend/resume callbacks.

GSPCA owns the V4L2 device, mode selection, streaming state flags, mutex, and control handler. The driver contributes frames with `gspca_frame_add()` rather than through packet scanning.

The workqueue is the major integration boundary. It relies on `gspca_dev->present`, `gspca_dev->streaming`, and under `CONFIG_PM`, `gspca_dev->frozen`, to terminate safely.

## Risks

Firmware loading is mandatory. Missing firmware, malformed ihex data, or a firmware record larger than one page prevents initialization.

The streaming loop allocates one buffer per stream start and uses synchronous USB operations. If stop handling fails to flush the worker, disconnect and power-off paths can race with bulk reads. The explicit lock release in `sd_stop0()` is necessary and sensitive to GSPCA locking semantics.

`vicam_read_frame()` treats any short read as fatal. This is appropriate for fixed-size frames but may make the driver brittle on noisy USB links.

Exposure request encoding includes hardware-specific thresholds and undocumented request bytes. The split between partial-frame exposure below 256 and frame-rate modification above 255 is protocol-sensitive.

The driver assumes a constant 64-byte header and ignores the similar footer by not reading it. If firmware or hardware variants alter framing, the image payload will be misaligned.

## Test/Build Signals

Build signals include successful compilation with firmware and ihex APIs, GSPCA, USB, workqueue, and V4L2 controls enabled. `MODULE_FIRMWARE()` should be visible to packaging systems.

Runtime tests need a ViCam device and installed firmware. Key signals are successful firmware upload, camera power on/off, workqueue termination on stream stop and disconnect, exact-size bulk reads, valid SGRBG8 frames for every advertised mode, and exposure/gain values reflected in subsequent frame requests.

Power-management testing should verify that streaming exits cleanly when frozen and restarts after resume through `sd_init()` and `sd_start()`.
