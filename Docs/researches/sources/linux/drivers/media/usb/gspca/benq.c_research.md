# Research: sources/linux/drivers/media/usb/gspca/benq.c

## Purpose
`benq.c` is a GSPCA subdriver for the Benq DC E300 USB camera. It exposes one JPEG capture mode, creates a custom two-endpoint isochronous receive setup, reconstructs JPEG frames from paired endpoint packets, and registers as a USB camera driver.

## Important APIs/Data Structures
- `struct sd` embeds `struct gspca_dev` as its first member for GSPCA casting.
- `vga_mode[]` declares a 320x240 JPEG mode.
- `reg_w()` sends vendor control writes.
- `sd_config()`, `sd_init()`, `sd_start()`, `sd_stopN()`, `sd_pkt_scan()`, and `sd_isoc_irq()` implement the `sd_desc` callbacks.
- `device_table[]` binds USB ID `04a5:3035`.

## Control Flow
At probe, `gspca_dev_probe()` allocates the subdriver state and calls `sd_config()`, which assigns the single mode and tells GSPCA not to create URBs automatically. `sd_start()` allocates four isochronous URBs, two on endpoint `0x83` and two on `0x82`, each with 32 packets of 64 bytes. The custom completion handler waits for a data endpoint URB, pairs it with the corresponding control/header endpoint URB, validates packet lengths/status, starts a new frame when the header packet indicates image start, appends header and data payloads through `gspca_frame_add()`, and resubmits both URBs. `sd_stopN()` sends stop register writes and restores the last alternate setting.

## Dependencies
- GSPCA core APIs for probing, frame assembly, disconnect, suspend, and resume.
- Linux USB isochronous URB allocation/submission APIs.
- Vendor-specific packet format where endpoint `0x83` contains frame metadata and endpoint `0x82` contains paired image data.

## Integration Points
The GSPCA Makefile builds this as `gspca_benq` under `CONFIG_USB_GSPCA_BENQ`. The GSPCA core owns V4L2 registration, but this subdriver owns nonstandard URB creation by setting `cam.no_urb_create = 1`.

## Risks
- `sd_start()` returns `-ENOMEM` on allocation failures but does not free any URBs already allocated in that loop, so partial allocation failure paths deserve review.
- The pairing logic assumes completion ordering where data URBs can safely inspect the corresponding header URB's packet descriptors and buffer.
- JPEG end-of-image is not checked; malformed streams rely on subsequent frame starts to terminate frames.
- The empty `sd_pkt_scan()` is intentional because custom IRQ handling does parsing, but this differs from most GSPCA subdrivers.

## Test/Build Signals
- Build requires `CONFIG_USB_GSPCA_BENQ` and the GSPCA core.
- Runtime validation includes probe on `04a5:3035`, successful custom URB allocation, frame delivery at 320x240 JPEG, stream stop, and suspend/resume through GSPCA callbacks.
- Useful failure logs are "ISOC bad lengths", "ISOC data error", and `usb_submit_urb` errors.
