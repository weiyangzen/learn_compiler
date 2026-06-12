# Research: sources/linux/drivers/mtd/ubi/nvmem.c

## Purpose

`nvmem.c` exposes selected UBI volumes as read-only NVMEM providers when their firmware node contains an `nvmem-layout` child. It bridges UBI volume notifications to Linux's nvmem provider framework.

## Important APIs And Data Structures

- `struct ubi_nvmem` tracks the registered `struct nvmem_device`, UBI device number, volume ID, usable LEB size, and list linkage.
- `ubi_nvmem_reg_read()` implements the NVMEM read callback by opening the UBI volume read-only and reading across LEB boundaries.
- `ubi_nvmem_add()` converts a `struct ubi_volume_info` into an `nvmem_config` and calls `nvmem_register()`.
- `ubi_nvmem_remove()` finds and unregisters a matching provider.
- `nvmem_notify()` handles `UBI_VOLUME_ADDED`, `UBI_VOLUME_RESIZED`, and `UBI_VOLUME_SHUTDOWN` notifications.

## Control Flow

On module init, the file registers a UBI volume notifier with existing-volume enumeration enabled. For each added volume, `ubi_nvmem_add()` checks for a firmware node and an `nvmem-layout` child, rejects impossible size data, allocates `struct ubi_nvmem`, fills `nvmem_config`, registers the provider, and adds it to the global list under `devices_mutex`.

Read requests compute initial LEB number and in-LEB offset from the byte offset. The loop clips each read to the remaining bytes in the current usable LEB, calls `ubi_read()` on the open volume descriptor, advances `lnum`, resets offset to zero, and closes the volume before returning.

Resize notifications remove the previous provider and then fall through to add a provider with updated geometry. Shutdown removes the provider. Module exit unregisters all tracked NVMEM devices and then unregisters the UBI notifier.

## Dependencies

This file depends on UBI exported APIs (`ubi_open_volume`, `ubi_close_volume`, `ubi_read`, notifier registration), `struct ubi_volume_info`, firmware node/device tree helpers, the nvmem provider framework, module init/exit support, and a local list protected by `devices_mutex`.

## Integration Points

The integration point is the UBI notifier chain implemented in `kapi.c` and invoked by volume management. Device-tree child layout data determines whether a volume becomes an NVMEM provider. Consumers interact with the resulting nvmem device, not with UBI directly.

## Risks

The read callback opens and closes the volume for every NVMEM read, so high-frequency reads pay UBI open overhead and can trigger static-volume first-open checks. Pointer arithmetic on `void *val` relies on kernel extension semantics. Provider size is `usable_leb_size * vi->size`; incorrect UBI volume info would expose incorrect NVMEM bounds. The list is global, so notifier ordering and module exit must preserve mutex-protected removal.

## Test/Build Signals

Build requires `CONFIG_NVMEM` provider headers and UBI notification symbols. Runtime signals include provider creation only for volumes with `nvmem-layout`, correct reads spanning multiple LEBs, removal/re-add after resize, removal on volume shutdown, and clean module unload with no leaked nvmem devices.
