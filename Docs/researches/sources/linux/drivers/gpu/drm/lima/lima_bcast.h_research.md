# Research: sources/linux/drivers/gpu/drm/lima/lima_bcast.h

## Purpose
This header declares the Mali-450 broadcast unit support used by the Lima PP pipeline.

## Important APIs/Data Structures
It forward-declares `struct lima_ip` and `struct lima_device`. Public functions are `lima_bcast_resume`, `lima_bcast_suspend`, `lima_bcast_init`, `lima_bcast_fini`, `lima_bcast_enable`, `lima_bcast_mask_irq`, and `lima_bcast_reset`.

## Control Flow
The header has no implementation flow. Callers initialize/resume the broadcast IP through the device IP descriptor table and use enable/reset/mask helpers during PP broadcast task execution and recovery.

## Dependencies
It depends on Lima core device/IP types from `lima_device.h` in C users.

## Integration Points
`lima_device.c` registers the bcast IP for Mali-450. `lima_pp.c` enables bcast for multi-PP jobs and masks/resets it on task errors.

## Risks
The API is only meaningful when the broadcast IP is present. Calling bcast helpers on Mali-400 or incomplete Mali-450 DT descriptions would be invalid unless callers check `present` or `bcast_processor`.

## Test/Build Signals
Build validates prototypes against `lima_bcast.c`. Runtime signals include successful Mali-450 multi-PP rendering with broadcast IRQ handling and recovery.
