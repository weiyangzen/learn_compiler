# Research: sources/linux/drivers/virtio/virtio_pci_modern_dev.c

## Purpose
This file provides the low-level register and capability access layer for modern virtio PCI devices. It discovers vendor capabilities, maps common/ISR/notify/device regions, and exports helpers for feature access, status, MSI-X vectors, queue programming, queue reset, notification mapping, and admin queue metadata.

## Important APIs and Data Structures
The main exported APIs are `vp_modern_probe()`, `vp_modern_remove()`, extended feature get/set helpers, driver-feature reads, generation/status helpers, queue reset helpers, queue/config vector helpers, queue address/enable/size/num helpers, `vp_modern_map_vq_notify()`, `vp_modern_avq_num()`, and `vp_modern_avq_index()`. They operate on `struct virtio_pci_modern_device`, its mapped `common`, `isr`, `notify_base`, optional `device` config mapping, notify multiplier, BAR bitmap, and capability metadata.

## Control Flow
`vp_modern_probe()` validates virtio PCI IDs, derives the virtio device ID, locates common/ISR/notify/vendor capabilities, sets DMA masks, optionally locates device config capability, requests all modern BARs, maps common and ISR regions, reads notify multiplier/length/offset, maps the notify page eagerly when compact or records the capability for per-queue mapping, and maps device-specific config if present. Error paths unmap in reverse order and release BARs. Register helpers select feature or queue indices before reading/writing the relevant fields, and notification mapping either returns an offset into the shared notify mapping or maps a small per-queue notify region.

## Dependencies
The file depends on PCI capability traversal, PCI BAR resource flags/lengths, PCI region request/release, `pci_iomap_range()`, DMA mask APIs, virtio PCI modern structure layouts, endian-aware virtio PCI IO helpers, delays for reset polling, and module symbol exports.

## Integration Points
`virtio_pci_modern.c` consumes this file to implement generic virtio config ops and queue setup. The common PCI probe relies on `vp_modern_probe()` returning `-ENODEV` when a device should be handled by legacy mode. Admin queue support in the higher layer reads `admin_queue_index` and `admin_queue_num` through the exported helpers.

## Risks
Capability mapping validates BAR ownership, capability length, alignment, offset overflow, and BAR bounds; mistakes here can map the wrong PCI resource or overrun a BAR. Queue reset waits in polling loops until both `queue_reset` and `queue_enable` clear, so a nonconforming device could stall progress. Notify offsets are multiplied by the device-provided multiplier and must not exceed the mapped notify length. Device config capability is optional, but callers using config get/set need the higher layer to install nodev ops when absent.

## Test and Build Signals
Build signals include ABI layout `BUILD_BUG_ON()` checks for virtio PCI structures. Runtime signals include successful discovery of common/ISR/notify capabilities, fallback to legacy when common config is absent, clean errors for missing mandatory capabilities, feature arrays read/written across all 32-bit selectors, status reset readback, queue size/address/enable programming, valid notify mapping, and clean unmap/release during removal.
