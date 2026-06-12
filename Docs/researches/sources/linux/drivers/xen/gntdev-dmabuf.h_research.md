# Research: sources/linux/drivers/xen/gntdev-dmabuf.h

## Purpose
This header declares the dma-buf extension interface used by the Xen grant device core.

## Important APIs and Data Structures
It forward-declares `struct gntdev_dmabuf_priv` and `struct gntdev_priv`, and declares initialization/finalization plus four ioctl handlers: export from refs, wait exported buffer released, import to refs, and import release.

## Control Flow
`gntdev_open()` calls `gntdev_dmabuf_init()` to create per-file dma-buf state. `gntdev_ioctl()` dispatches dma-buf ioctl commands to the declared handlers. `gntdev_release()` calls `gntdev_dmabuf_fini()` to release import state and free the private object.

## Dependencies
The header depends on public Xen gntdev ioctl definitions from `<xen/gntdev.h>` and on the `struct file` type being visible to compilation units that include it.

## Integration Points
`gntdev.c` includes this header under `CONFIG_XEN_GNTDEV_DMABUF`. `gntdev-dmabuf.c` implements all declared functions and uses the opaque private type to isolate dma-buf state from the core grant-device path.

## Risks
The header has no fallback stubs, so inclusion and ioctl dispatch must remain guarded by `CONFIG_XEN_GNTDEV_DMABUF`. Prototype drift between this header and `gntdev-dmabuf.c` would break the optional feature build.

## Test and Build Signals
Build signals include successful gntdev compilation when dma-buf support is enabled and no references to these prototypes when it is disabled. Runtime signals are covered by the corresponding dma-buf ioctls in `gntdev-dmabuf.c`.
