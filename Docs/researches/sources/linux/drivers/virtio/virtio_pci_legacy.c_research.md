# Research: sources/linux/drivers/virtio/virtio_pci_legacy.c

## Purpose
This file adapts the legacy virtio PCI register interface to generic virtio config operations. It is the mode-specific frontend used when common PCI probing selects a legacy or transitional device operating through BAR0 legacy IO registers.

## Important APIs and Data Structures
The file fills a `struct virtio_config_ops` table with legacy implementations for feature negotiation, config read/write, status/reset, queue discovery/deletion, bus name, and queue affinity. It uses `struct virtio_pci_device` plus the embedded `struct virtio_pci_legacy_device` and calls low-level helpers such as `vp_legacy_get_features()`, `vp_legacy_set_features()`, `vp_legacy_set_status()`, `vp_legacy_get_queue_size()`, `vp_legacy_set_queue_address()`, and `vp_legacy_queue_vector()`.

## Control Flow
`virtio_pci_legacy_probe()` initializes the embedded legacy device, maps the ISR, copies the virtio ID, installs config ops, and provides common-layer callbacks for config vector, queue setup, and queue deletion. Queue setup selects the queue, rejects unavailable or already active queues, creates a legacy vring, verifies the descriptor PFN fits in the legacy register format, writes the queue PFN, sets `vq->priv` to the notify register, and optionally assigns an MSI-X vector. Reset writes status 0, reads status back to flush, then synchronizes pending vectors.

## Dependencies
The file depends on `virtio_pci_common.h`, low-level legacy helper exports from `virtio_pci_legacy_dev.c`, generic vring creation/deletion, legacy virtio PCI register layout, MSI-X vector constants, and the common interrupt/queue management helpers.

## Integration Points
The common PCI driver calls `virtio_pci_legacy_probe()` as a fallback or when `force_legacy` is requested. After successful probe, common `vp_find_vqs()` invokes this file's `setup_vq()` and `del_vq()` callbacks. Generic virtio device drivers use the installed config ops without knowing the transport is legacy.

## Risks
Legacy virtio PCI supports only 32 feature bits, enforced with `BUG_ON()` in finalize. Queue addresses are represented as a 32-bit PFN shifted by `VIRTIO_PCI_QUEUE_ADDR_SHIFT`, so vrings above the addressable range fail. Config access is byte-at-a-time and offset by MSI-X layout, so incorrect `msix_enabled` state would address the wrong config bytes. Status setting forbids zero except through reset.

## Test and Build Signals
Build coverage requires `CONFIG_VIRTIO_PCI_LEGACY`. Runtime signals include successful binding to device IDs handled by the legacy low-level probe, correct 32-bit feature negotiation, queue PFN writes and notify-register kicks, MSI-X queue vector assignment when available, clean queue deactivation on teardown, and expected `-E2BIG`, `-ENOENT`, or `-EBUSY` queue setup failures.
