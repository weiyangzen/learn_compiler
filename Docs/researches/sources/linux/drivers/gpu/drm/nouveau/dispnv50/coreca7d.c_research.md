# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/coreca7d.c

## Purpose
This file implements Blackwell/GB202 ca7d display core behavior. It updates notifier programming to physical notifier addresses, programs window physical bindings and head/tile usage bounds, and selects Blackwell head and CRC support.

## Important APIs/Data Structures
- `coreca7d_update()` emits physical notifier address methods, cursor/window interlocks, and an update with ELV release enabled.
- `coreca7d_init()` programs eight windows and four heads with usage bounds, tile masks, and tile sizes.
- `coreca7d` selects `headca7d`, `sorc37d`, optional `crcca7d`, GB202 caps class, and shared c37d notifier wait/init helpers.
- `coreca7d_new()` uses the shared core constructor.

## Control Flow
Initialization programs all window and head capability bounds directly through NVCA7D methods and enables window assignment. Updates optionally point the core at the sync BO notifier physical address, enable notification, emit interlock flags, send the update, and disable notification.

## Dependencies
It depends on c97b push helpers, CA7D class definitions, nouveau BO address helpers, and common c37d-style notifier/caps functions.

## Integration Points
`nv50_core_new()` selects this for GB202 display core classes. CRC integration pairs it with `crcca7d`, which also uses physical notifier addresses rather than legacy CTXDMA handles.

## Risks
Window count and head count are hard-coded to eight and four. Physical-address notifier setup is different from prior classes and must match sync BO allocation and alignment. `primary_crc` handling in paired CRC paths must be valid for supported sources.

## Test/Build Signals
Signals include successful GB202 core initialization, valid head tile mask programming, completed update notifications, and working CRC/reporting paths without CTXDMA handles.
