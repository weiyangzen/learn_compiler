# Research: sources/linux/drivers/media/pci/ivtv/ivtvfb.c

## Purpose
Provides a Linux framebuffer device for the cx23415 OSD framebuffer on ivtv cards, exposing OSD memory through fbdev operations, framebuffer ioctls, and optional DMA writes.

## Important APIs/Data Structures
The file defines module parameters, `struct osd_info`, `struct ivtv_osd_coords`, `ivtvfb_ops`, module init/exit, and callbacks for registering against existing ivtv devices. Important operations include `ivtvfb_write`, `ivtvfb_ioctl`, `ivtvfb_check_var`, `ivtvfb_set_par`, `ivtvfb_pan_display`, `ivtvfb_setcolreg`, `ivtvfb_blank`, and restore/cleanup helpers.

## Control Flow
Module init finds ivtv PCI devices and initializes cards with video output. Card init checks PAT constraints, allocates `osd_info`, queries firmware framebuffer base/size, maps OSD memory, creates an initial fb mode, registers the framebuffer, enables OSD output, and enables overlay caps on decoder streams. Writes use direct copy for small/misaligned data and UDMA for larger aligned transfers. Set-par validates mode, programs pixel format, flicker state, OSD coordinates, display window, and YUV tracking state. Cleanup unregisters fbdev and releases mappings/resources.

## Dependencies
Depends on fbdev, ivtv firmware/mailbox/UDMA/card helpers, x86 PAT memtype handling, V4L2 output state, and saa7127 subdevice streaming.

## Integration Points
Integrates with the ivtv driver through `driver_for_each_device`, `itv->osd_info`, `itv->ivtvfb_restore`, OSD overlay capabilities, YUV OSD tracking, and shared UDMA.

## Risks
Framebuffer memory bounds, write-combining setup, DMA alignment, and mode validation are critical. Cleanup assumes `osd_info` is present for video-output cards. OSD changes can affect YUV overlay positioning.

## Test/Build Signals
Build with `CONFIG_FB`, `CONFIG_VIDEO_FB_IVTV`, and x86 PAT variants. Runtime signals include fb device registration, `fbset` mode changes, panning, palette updates, vblank ioctls, DMA framebuffer writes, blank/unblank, and clean module unload.
