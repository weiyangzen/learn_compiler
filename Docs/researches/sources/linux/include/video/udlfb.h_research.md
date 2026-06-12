# Research: sources/linux/include/video/udlfb.h

## Purpose
This header defines private structures, deprecated DisplayLink framebuffer ioctls, USB transfer limits, compression thresholds, and deferred-I/O timing constants for the udlfb USB framebuffer driver.

## Important APIs/Data Structures
`DLFB_IOCTL_RETURN_EDID` and `DLFB_IOCTL_REPORT_DAMAGE` are legacy ioctls, with `struct dloarea` carrying damage rectangles. `struct urb_node` and `struct urb_list` manage USB URBs with locking and a semaphore limit. `struct dlfb_data` is the central driver state: USB device, fb_info, URB pool, backing buffer, EDID, render/pixel state atomics, pseudo-palette, blank mode, damage tracking, work item, fb_ops, mmap count, metrics, current mode, and deferred-free list. Constants define USB request IDs, transfer sizes, BPP, RLE/RLX/raw command minimums, write delays, and alignment helpers.

## Control Flow
Framebuffer drawing marks damage in `dlfb_data`, schedules `damage_work`, compares against the backing buffer, compresses changed regions into DisplayLink commands, and sends them through URBs from `urb_list`. EDID and I2C-like requests use the vendor request IDs. Ioctl paths either return EDID or report damaged rectangles.

## Dependencies
The header assumes Linux USB, fbdev, list, spinlock, semaphore, mutex, workqueue, atomic, and alignment definitions are already visible from the including driver. It is a private driver header rather than a standalone public API.

## Integration Points
It integrates fbdev operations with USB bulk transfer scheduling, sysfs metrics, deferred I/O, EDID retrieval, mmap tracking, and legacy DisplayLink X server damage reporting.

## Risks
Damage coordinates must be locked consistently or updates can be lost. URB limits and `MAX_TRANSFER` must respect USB and page-size constraints. Compression thresholds are tuned for 16bpp and can fail if `BPP` changes without command-format updates. Legacy ioctls are noted as deprecated but still externally depended on.

## Test/Build Signals
Build signals include successful udlfb compilation with USB/fbdev/workqueue types. Runtime signals include EDID return, damage reports triggering USB traffic, metrics increasing plausibly, no URB leaks under repeated updates, and correct deferred-I/O refresh behavior.
