# Research: sources/linux/drivers/eisa/virtual_root.c

## Purpose
This file implements a fallback virtual EISA root device for systems without a discoverable PCI-EISA bridge. It gives the EISA core a platform-device parent and an I/O-port root spanning `ioport_resource`.

## Important APIs and Data Structures
`eisa_root_dev` is a static `platform_device` named `eisa`. `eisa_bus_root` is the associated `struct eisa_root_device`. The `force_probe` module parameter controls whether probing proceeds even if slot 0/mainboard checks fail.

## Control Flow
`device_initcall(virtual_eisa_root_init)` registers the platform device, copies the `force_probe` setting into the root, stores driver data, and calls `eisa_root_register()`. If registration fails, usually because a real bridge root already claimed the resource, it quietly unregisters the platform device.

## Dependencies
The file depends on platform devices, EISA core APIs, module parameters, and x86-only Kconfig selection through `CONFIG_EISA_VIRTUAL_ROOT`. The default `force_probe` is enabled when VLB priming is configured.

## Integration Points
It integrates with `eisa-bus.c` as a root provider and is intentionally linked after other root providers by the EISA Makefile so it acts as a fallback.

## Risks
Because it uses the global `ioport_resource` and bus base zero, incorrect use on unsupported systems can probe arbitrary legacy I/O ranges. The Kconfig dependency limits this to x86, matching the source comment.

## Test and Build Signals
Build requires `CONFIG_EISA_VIRTUAL_ROOT`. Runtime signs are platform device registration and EISA probing logs if no real bridge registered first; quiet unregister is expected when another root provider wins.
