# Research: sources/linux/drivers/gpu/drm/qxl/qxl_drv.h

## Purpose
This is the central private QXL driver header. It defines driver metadata, core driver state, GEM/TTM object wrappers, release tracking, display structures, memory slots, debugfs state, and function prototypes shared by all QXL implementation files.

## Important APIs/data structures
- `struct qxl_bo` wraps `ttm_buffer_object` with placement, mapping, surface metadata, shadow BO linkage, and primary/dumb flags.
- `struct qxl_device` embeds `drm_device` and holds PCI resource ranges, ROM/RAM mappings, rings, memslots, GEM lists, IRQ counters, work items, IDRs, mappings, release pools, monitor config state, and display properties.
- `struct qxl_release` embeds a DMA fence, release ID/type, release BO location, `drm_exec`, and BO dependency list.
- `qxl_bo_physical_address()` combines memslot high bits with BO resource offset.
- Prototypes expose device, modeset, GEM, TTM, command, release, drawing, debugfs, PRIME, IRQ, surface, and ioctl APIs.

## Control flow
The header has no standalone runtime flow, but its prototypes define the call graph among QXL files. Inline physical address selection chooses the main or surface memslot based on the BO memory type.

## Dependencies
The header depends on DRM core, CRTC, encoder, exec, GEM, TTM, ioctl, dma-fence, firmware, workqueue, and the protocol definitions in `qxl_dev.h`.

## Integration points
All listed QXL implementation files include this header directly or indirectly. It is the contract between PCI probe, KMS setup, memory management, command submission, release fencing, debugfs, and userspace ioctl handling.

## Risks
`qxl_bo_physical_address()` contains a TODO about locking around `bo->tbo.resource->start`, so callers rely on reservation discipline outside the helper. Many fields in `qxl_device` are mutable across IRQ, workqueue, modeset, ioctl, and cleanup paths, making locking conventions important.

## Test/build signals
Compile success across every QXL translation unit is the main signal that shared structures and prototypes agree. Runtime signals include correct memslot address calculation, valid release fencing, and consistent object state across GEM, TTM, and display paths.
