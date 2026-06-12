# Research: sources/linux/drivers/media/usb/gspca/finepix.c

## Purpose
This file implements a gspca subdriver for Fujifilm FinePix still cameras that can stream low-resolution JPEG frames over bulk USB. It supports a single 320x240 JPEG capture mode and handles data transfer in a driver-managed workqueue rather than through the normal gspca packet scanner.

## Important APIs/Data Structures
`struct usb_fpix` embeds `struct gspca_dev` and owns a `work_struct` used by `dostream()`. `fpix_mode` describes the only exported V4L2 mode. `command()` sends class/interface control messages for camera reset and frame request. `sd_desc` intentionally has no `pkt_scan`; it supplies config, init, start, and `stop0`.

## Control Flow
`sd_config()` enables bulk transfer, sets `FPIX_MAX_TRANSFER` as the buffer size, and initializes the work item. `sd_start()` sends a reset command, reads and ignores its bulk response, issues an initial frame request, clears the bulk halt, and schedules `dostream()`. The workqueue loop repeatedly requests a frame, reads bulk chunks, adds first/intermediate data depending on previous packet state, and finishes a frame when a short transfer or JPEG EOI marker is seen. `sd_stop0()` temporarily drops `usb_lock` to flush the workqueue safely.

## Dependencies
The file depends on gspca bulk URB allocation, V4L2/vb2 frame delivery, synchronous USB bulk/control APIs, and kernel workqueues. It relies on gspca core state flags `present`, `streaming`, and PM `frozen` to terminate the work loop.

## Integration Points
Probe matches many Fujifilm USB product IDs under vendor `04cb`. gspca creates one bulk URB, but this driver uses the URB's pipe and transfer buffer directly via `usb_bulk_msg()`. Frame completion is still integrated through `gspca_frame_add()`.

## Risks
The stream loop is timing-sensitive; `NEXT_FRAME_DELAY` is explicitly required to avoid disconnects. Missing or incomplete JPEG EOI is tolerated, which may deliver malformed frames. Since the driver manages blocking USB reads in a workqueue, lock ordering around `usb_lock` and `flush_work()` is important. There are no V4L2 controls or packet-level validation beyond transfer size and EOI.

## Test/Build Signals
Build signal is successful compilation of the FinePix subdriver. Runtime signals are probe on listed `04cb` products, successful reset/frame-request control transfers, no workqueue hangs on streamoff/disconnect, and userspace receiving 320x240 JPEG buffers without repeated USB timeouts.
