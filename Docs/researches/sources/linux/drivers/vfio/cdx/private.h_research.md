# Research: sources/linux/drivers/vfio/cdx/private.h

## Purpose
This header defines private VFIO CDX structures, region offset encoding, bus-master support flags, and conditional IRQ helper prototypes.

## Important APIs and Data Structures
`VFIO_CDX_OFFSET_SHIFT` encodes region index into VFIO offsets. `vfio_cdx_index_to_offset()` maps a region index to an offset. `struct vfio_cdx_irq`, `struct vfio_cdx_region`, and `struct vfio_cdx_device` carry interrupt, MMIO resource, and VFIO device state.

## Control Flow
There is no standalone runtime flow. The header shapes `main.c` and `intr.c`: main code stores resource metadata and dispatches IRQ setup, while interrupt code fills `cdx_irqs` and `msi_count`.

## Dependencies
It includes mutex definitions and relies on VFIO, CDX, eventfd, and resource types included by users. `CONFIG_GENERIC_MSI_IRQ` controls whether real IRQ functions are declared or inline stubs are compiled.

## Integration Points
`main.c` consumes all structures and offset helpers. `intr.c` provides the real `vfio_cdx_set_irqs_ioctl()` and `vfio_cdx_irqs_cleanup()` when MSI is available.

## Risks
The stub path returns `-EINVAL` for IRQ setup, so callers must tolerate unsupported interrupts. Region offset shift must remain compatible with VFIO userspace expectations and avoid overlap with per-region offsets.

## Test and Build Signals
Build with generic MSI should resolve external IRQ functions from `intr.c`; build without it should compile using static stubs. Region info offsets should equal `index << 40`.
