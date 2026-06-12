# Research: sources/linux/drivers/sbus/char/openprom.c

## Purpose
Implements `/dev/openprom`, a misc character driver exposing SunOS/Solaris and NetBSD-compatible ioctl access to the SPARC PROM/Open Firmware device tree and options.

## Important APIs/Data Structures
Per-file `DATA` stores the current SunOS ioctl node and last BSD ioctl node. Global `options_node` points at `/options`, protected by `openprom_mutex`. Main helpers include `copyin`, `getstrings`, `copyout`, `opromgetprop`, `opromnxtprop`, `opromsetopt`, `opromnext`, `oprompci2node`, `oprompath2node`, `opromgetbootargs`, BSD helpers `opiocget`, `opiocnextprop`, `opiocset`, and `opiocgetnext`. File operations are `openprom_ioctl`, `openprom_compat_ioctl`, `openprom_open`, and `openprom_release`.

## Control Flow
Module init registers the misc device and locates `/options`. Open allocates per-file state and sets the current node to root. The top-level ioctl handler checks read/write file mode, selects SunOS/Solaris or NetBSD command handling, and serializes access with `openprom_mutex`. SunOS commands copy an `openpromio` buffer, operate on the current or options node, then copy results back. BSD commands use `opiocdesc` or phandle arguments to get/set properties and walk nodes.

## Dependencies
Depends on SPARC PROM/OF APIs, miscdevice infrastructure, user-copy helpers, phandle/device-node traversal, optional PCI support for `OPROMPCI2NODE`, and `asm/openpromio.h` ABI definitions.

## Integration Points
User-space PROM tools and EEPROM utilities use this device. The driver bridges old SunOS/Solaris `OPROM*` ioctls, NetBSD `OPIOC*` ioctls, Linux OF property accessors, and saved kernel command line reporting.

## Risks
This is a broad firmware mutation ABI: write-mode ioctls call `of_set_property`. Some node references are stored without visible reference balancing. Compat ioctl supports only SunOS/Solaris commands because BSD commands contain embedded pointers. Buffer-size handling caps SunOS buffers at `OPROMMAXPARAM`, and path/property operations must maintain legacy ABI semantics.

## Test/Build Signals
Build with `CONFIG_SUN_OPENPROMIO`, with and without `CONFIG_PCI`. Runtime tests should open `/dev/openprom`, walk root/child/sibling nodes, get and next properties, read and set options with correct file modes, test BSD ioctls, verify compat SunOS ioctls, and confirm init fails cleanly if `/options` is absent.
