# Research: sources/linux/drivers/vfio/pci/vfio_pci_rdwr.c

## Purpose

This file implements VFIO PCI BAR, ROM, VGA, and ioeventfd read/write support. It provides endian-aware MMIO and I/O-port access helpers, hides MSI-X table ranges from direct BAR access, handles ROM mapping, arbitrates legacy VGA resources, and registers eventfd-triggered BAR writes.

## Important APIs and Data Structures

- `vfio_pci_core_ioread8/16/32/64()` and `vfio_pci_core_iowrite8/16/32/64()` are exported low-level access helpers with optional memory-enable checks.
- `vfio_pci_core_do_io_rw()` copies between userspace and an `__iomem` region using aligned 1/2/4/8-byte accesses and an excluded range.
- `vfio_pci_core_setup_barmap()` validates that the core already requested and iomapped a BAR.
- `vfio_pci_bar_rw()` handles standard BAR and ROM region reads/writes.
- `vfio_pci_vga_rw()` handles optional legacy VGA memory and I/O ranges.
- `vfio_pci_ioeventfd()` registers or unregisters eventfd-triggered BAR writes.
- `struct vfio_pci_ioeventfd` is declared in `vfio_pci_priv.h`.

## Control Flow

BAR reads and writes compute the VFIO region index and masked offset, verify region size, map ROM specially when needed, ensure normal BARs have a valid `barmap`, set an excluded range for MSI-X table bytes, and call `vfio_pci_core_do_io_rw()`. The shared I/O loop chooses the widest aligned access up to the maximum allowed width, skips excluded bytes by dropping writes and returning `0xff` on reads, and advances the user buffer and offset.

ROM access maps the PCI ROM or shadow ROM for each read, treats unused ROM BAR space as excluded, and limits access width to dword to avoid devices that fault on qword ROM accesses. VGA access validates legacy VGA ranges, maps the appropriate memory or I/O port window, acquires the VGA arbiter resource, performs I/O without command-memory testing, then releases the arbiter.

Ioeventfd registration is limited to BAR0-BAR5, rejects writes beyond the BAR, rejects overlap with the MSI-X table, rejects 8-byte writes, enforces a per-device cap, maps the BAR, and enables a virqfd. The fast handler tries a nonblocking read lock on `memory_lock`; if contended, the threaded handler performs the write.

## Dependencies

The file depends on PCI resource APIs, I/O accessors, user copy helpers, VGA arbitration, virqfd helpers, and `memory_lock`/`__vfio_pci_memory_enabled()` from config/core code. Endianness is handled through architecture-aware `ioread*` and `iowrite*` aliases.

## Integration Points

- `vfio_pci_core_read()` and `vfio_pci_core_write()` route BAR, ROM, and VGA regions here.
- `vfio_pci_core_ioctl_ioeventfd()` calls `vfio_pci_ioeventfd()`.
- `virtio/legacy_io.c` uses exported ioread/iowrite helpers for virtio notify access.
- `vfio_pci_core_mmap()` calls `vfio_pci_core_setup_barmap()` before installing BAR mmap fault handlers.
- Interrupt code relies on the MSI-X table exclusion to keep userspace from programming MSI-X through ordinary BAR writes.

## Risks

The excluded MSI-X table range is critical; allowing direct writes there could bypass VFIO IRQ management. Memory-enable checks must wrap MMIO accesses without deadlocking with reset and power paths. Ioeventfd fast handlers run under virqfd constraints and must fall back to the threaded path on lock contention. ROM mapping and VGA arbitration are legacy-sensitive and can expose platform quirks.

## Test and Build Signals

Build with `CONFIG_VFIO_PCI_CORE` and, for VGA paths, `CONFIG_VFIO_PCI_VGA`. Runtime signals include BAR read/write behavior for MMIO and I/O BARs, ROM reads with `0xff` padding beyond actual ROM content, MSI-X table reads returning `0xff` through BAR access, VGA legacy region access when enabled, ioeventfd registration/unregistration, and ioeventfd rejection for MSI-X overlap or unsupported widths.
