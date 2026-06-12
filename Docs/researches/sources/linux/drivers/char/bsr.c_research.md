# Research: sources/linux/drivers/char/bsr.c

## Purpose
`bsr.c` exposes IBM POWER Barrier Synchronization Registers as character devices. These MMIO regions provide a hardware-assisted synchronization primitive where processes coordinate via byte writes to broadcast completion state across large SMP systems.

## Important APIs and Data Structures
- `struct bsr_dev` tracks one exported BSR instance: physical address, mappable length, register byte width, stride, derived type/index, cdev state, and sysfs-visible device object.
- The file operations are minimal: `bsr_open()` binds a `bsr_dev` to `filp->private_data`, and `bsr_mmap()` maps the hardware register region into userspace uncached.
- Sysfs attributes `bsr_size`, `bsr_stride`, and `bsr_length` are exported through `bsr_class`.
- Discovery logic is implemented by `bsr_add_node()`, `bsr_create_devs()`, and `bsr_init()`.

## Control Flow
- Module init locates the first device-tree node compatible with `ibm,bsr`, registers the `bsr` class, allocates a character-device region, and iterates compatible nodes to create one `bsr_dev` per `reg` entry.
- `bsr_add_node()` reads `ibm,lock-stride` and `ibm,#lock-bytes`, converts each `reg` entry into a resource, classifies the BSR width into a type bucket, allocates a cdev, creates a sysfs device, and appends it to the global list.
- `bsr_mmap()` enforces uncached mappings and supports a special case where a sub-page BSR can still be mapped as one 4 KiB page.
- Exit and error handling funnel through `bsr_cleanup_devs()`, which deletes cdevs/devices and frees all list entries.

## Dependencies
- Depends on the Open Firmware/device-tree API, character-device core, sysfs device classes, and architecture MMIO remapping helpers.
- The file assumes POWER hardware semantics described in the top-level comment: single-byte writes only, aligned wider reads allowed, and required userspace memory barriers around updates.

## Integration Points
- Userspace integration is through `/dev/bsr*` character devices plus per-device sysfs attributes.
- Platform integration is through `ibm,bsr` device-tree nodes and their associated address/stride/width properties.

## Risks
- The driver intentionally maps raw hardware to userspace, so misuse by applications can violate the hardware's single-byte-write requirement.
- Length handling has a special case for devices smaller than a page but larger than 4 KiB on large-page systems; that logic is subtle and platform-specific.
- Error handling in `bsr_add_node()` tears down all previously created devices on some failures, so partial discovery is not preserved.

## Test/Build Signals
- Build signal is mainly successful OF and cdev integration.
- Runtime success means `ibm,bsr` nodes exist, `/dev/bsr*` devices are created, and sysfs attributes report sane size/stride/length values.
- There are no tests here; mapping behavior and userspace synchronization correctness must be validated on POWER hardware.
