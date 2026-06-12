# Research: sources/linux/drivers/xen/privcmd.h

## Purpose
This header declares the file-operation objects and miscdevice shared between the core privcmd implementation and the Xen privcmd buffer implementation.

## Important APIs and Data Structures
It exposes `xen_privcmd_fops`, `xen_privcmdbuf_fops`, and `xen_privcmdbuf_dev`. These declarations let separately compiled privcmd-related code register and reference both the main hypercall passthrough file operations and the hypercall buffer misc device.

## Control Flow
The header has no executable flow. It is included by `privcmd.c`, which registers `xen_privcmd_fops` directly and also registers `xen_privcmdbuf_dev` supplied elsewhere.

## Dependencies
The header depends on `<linux/fs.h>` for `struct file_operations` and on a visible `struct miscdevice` declaration from included kernel headers in users of the header.

## Integration Points
`privcmd.c` includes this file to tie the main misc device to the separate buffer fops/device. Any implementation file defining `xen_privcmdbuf_fops` and `xen_privcmdbuf_dev` must match these extern declarations.

## Risks
Because it has no include guard, repeated inclusion could duplicate declarations, although they are extern declarations and generally harmless. The header assumes including translation units have or obtain the `miscdevice` type definition.

## Test and Build Signals
Build signals are link-time: `privcmd.c` must resolve `xen_privcmdbuf_fops` and `xen_privcmdbuf_dev`, and all declarations must match the defining object files. There are no standalone runtime tests for this header.
