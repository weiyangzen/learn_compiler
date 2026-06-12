# Research: sources/linux/drivers/block/xen-blkback/Makefile

## Purpose
This `Makefile` defines the build composition for the Xen block backend driver. Its job is small but important: it ties the backend feature to a Kconfig symbol and declares which object files are linked into the final `xen-blkback.o` module.

## Important APIs and data structures
- `obj-$(CONFIG_XEN_BLKDEV_BACKEND) := xen-blkback.o` is the Kbuild gate. The backend only builds when `CONFIG_XEN_BLKDEV_BACKEND` is enabled.
- `xen-blkback-y := blkback.o xenbus.o` declares the module’s object list. `blkback.o` provides request execution and grant mapping, while `xenbus.o` provides xenbus-facing setup and backend coordination.

## Control flow
- There is no runtime control flow in this file. Its build-time flow is: evaluate the Kconfig symbol, include or skip the module target, and if included, link `blkback.o` and `xenbus.o` into a single backend module artifact.

## Dependencies
- The build depends directly on `CONFIG_XEN_BLKDEV_BACKEND`.
- It depends on the presence of `blkback.o` and `xenbus.o` as sibling compilation units in the same directory.
- Indirectly, because this is a Xen backend module, it also depends on the Xen-enabled kernel build environment and whatever Kconfig dependencies gate `CONFIG_XEN_BLKDEV_BACKEND`.

## Integration points
- The file integrates with Linux Kbuild rather than runtime kernel APIs.
- It is the build junction between the block-I/O backend implementation in `blkback.c` and xenbus/backend plumbing in `xenbus.c`.
- The resulting module name `xen-blkback.o` matches the module identity exported by the implementation files.

## Risks
- The object list is intentionally minimal. If backend logic grows new compilation units and this file is not updated, the module can build without required functionality or fail at link time.
- Because `xenbus.o` is linked alongside `blkback.o`, interface drift between those files can surface as compile or link failures that this Makefile alone does not constrain.
- Renaming files without updating these assignments will break the backend build immediately.

## Test/build signals
- The strongest signal is the Kbuild conditional itself: enabling `CONFIG_XEN_BLKDEV_BACKEND` should produce a `xen-blkback` module from exactly two objects.
- The concise object list is also a maintenance signal: the backend implementation is split between request-path logic (`blkback.o`) and bus/control-plane logic (`xenbus.o`), with no other translation units participating from this directory.
