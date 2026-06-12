# Research: sources/linux/arch/arc/kernel/arc_hostlink.c

## Purpose
Implements a minimal misc device exposing the MetaWare hostlink buffer to ARC Linux user space.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
Initialization registers a `hostlink` misc device. The ioctl returns the static buffer address and `mmap` remaps it uncached into user space via `io_remap_pfn_range()`.

## Dependencies
- Includes: <linux/fs.h>		/* file_operations */, <linux/miscdevice.h>, <linux/mm.h>		/* VM_IO */, <linux/module.h>, <linux/uaccess.h>

## Integration Points
Only built with `CONFIG_ARC_METAWARE_HLINK`; integrates with miscdevice registration and userspace tooling that knows the hostlink protocol.

## Risks
The driver exposes a raw shared buffer with almost no validation or multiplexing. It assumes the hostlink contract around physical addressing and uncached access remains valid.

## Test/Build Signals
Build-gated by `CONFIG_ARC_METAWARE_HLINK`; runtime signal is successful device registration and working `mmap`/ioctl interaction.
