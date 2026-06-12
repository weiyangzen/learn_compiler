# Research: sources/linux/drivers/virtio/virtio_mmio.c

## Purpose
This file implements the platform-bus transport for virtio-mmio devices. It maps the virtio MMIO register window, exposes it through `virtio_config_ops`, creates vrings, handles the single device IRQ, and supports instantiation through platform data, devicetree, ACPI, or the optional command-line device parameter.

## Important APIs and Data Structures
`struct virtio_mmio_device` wraps `struct virtio_device`, the owning `platform_device`, the mapped register base, and the MMIO version. The main config operations are `vm_get_features()`, `vm_finalize_features()`, `vm_get()`, `vm_set()`, `vm_generation()`, status/reset helpers, `vm_find_vqs()`, `vm_del_vqs()`, `vm_get_shm_region()`, and `vm_synchronize_cbs()`. `virtio_mmio_probe()` and `virtio_mmio_remove()` are the platform driver entry points.

## Control Flow
Probe allocates the transport object, maps resource 0, validates the magic value and version, reads virtio device/vendor IDs, sets DMA masks, stores drvdata, and registers the virtio device. Feature negotiation reads/writes high and low 32-bit feature selectors and rejects version 2 devices that fail to negotiate `VIRTIO_F_VERSION_1`. Queue discovery requests the platform IRQ, optionally enables wakeup, selects each queue, verifies it is available, creates a vring, writes queue size and address registers, and activates it via PFN for version 1 or split descriptor/avail/used registers for version 2. The interrupt handler acknowledges the MMIO interrupt status, forwards config changes, and dispatches vring interrupts.

## Dependencies
The file depends on platform devices/resources, MMIO accessors, virtio core/config/ring APIs, DMA mask setup, OF and ACPI match tables, IRQ handling, system sleep support, and optional command-line device creation through kernel parameters.

## Integration Points
The `virtio_mmio_config_ops` table is the bridge to generic virtio drivers. Devicetree nodes with `compatible = "virtio,mmio"` and ACPI ID `LNRO0005` bind to this driver. The optional `device=` module parameter creates child platform devices under a synthetic parent. Shared-memory regions are exposed through `get_shm_region`, and suspend/resume delegates to `virtio_device_freeze()`/`virtio_device_restore()`.

## Risks
Legacy MMIO v1 queues can only express a 32-bit PFN, so high-memory vring placement fails with `-E2BIG`. Queue setup must deactivate partially initialized queues on error or stale device state can remain. Version 2 config access only supports 1, 2, 4, and 8 byte accesses and uses little-endian conversion, so invalid lengths trigger `BUG()`. The command-line parser must reject malformed resource strings, and wake IRQ enablement is conditional on the devicetree `wakeup-source` property.

## Test and Build Signals
Build signals include successful compilation with platform, OF/ACPI, PM, and optional `CONFIG_VIRTIO_MMIO_CMDLINE_DEVICES`. Runtime signals include correct magic/version probing, virtio devices appearing from DT/ACPI or `virtio_mmio.device=...`, queue creation and interrupt delivery, shared-memory region reads, suspend/resume restore of v1 guest page size, and clear errors for bad magic, unsupported versions, missing IRQs, or 32-bit PFN overflow.
