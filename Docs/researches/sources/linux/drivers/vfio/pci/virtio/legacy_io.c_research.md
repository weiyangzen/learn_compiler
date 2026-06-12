# Research: sources/linux/drivers/vfio/pci/virtio/legacy_io.c

## Purpose

This file implements optional legacy I/O emulation for virtio-net PCI VFs that do not expose a real BAR0. It overlays a virtual transitional virtio BAR0 and selected config-space fields while using virtio PCI admin legacy commands to access common and device configuration and using the real notify BAR for queue notifications.

## Important APIs and Data Structures

- `virtiovf_init_legacy_io()` allocates the virtual BAR0 buffer and discovers notify BAR/offset.
- `virtiovf_open_legacy_io()` resolves the notify `__iomem` address after the core maps BARs.
- `virtiovf_support_legacy_io()` gates support to virtio-net device `0x1041`, PF legacy admin support, and absent BAR0.
- `virtiovf_pci_core_read()` and `virtiovf_pci_core_write()` wrap generic VFIO reads/writes.
- `virtiovf_pci_ioctl_get_region_info()` overrides BAR0 size and flags.
- `virtiovf_legacy_io_reset_done()` clears cached PCI command state after reset.
- Legacy state lives in `struct virtiovf_pci_core_device` under `CONFIG_VIRTIO_VFIO_PCI_ADMIN_LEGACY`.

## Control Flow

Initialization queries notify info via `virtio_pci_admin_legacy_io_notify_info()`, computes the virtual BAR0 size as the transitional config offset plus virtio-net config size, allocates the power-of-two buffer, and initializes `bar_mutex`.

Config reads first delegate to `vfio_pci_core_read()` then patch returned bytes when the access intersects device ID, command, revision, BAR0, subsystem ID, or subsystem vendor ID. Config writes cache user writes to PCI command and BAR0 before delegating to the core. The cached command controls whether virtual BAR0 I/O is accepted.

BAR0 accesses reject disabled I/O decode or out-of-range positions, resume runtime PM, and either access `VIRTIO_PCI_QUEUE_NOTIFY` through the real notify address with VFIO core I/O helpers or issue virtio admin legacy common/device read/write commands. Region-info queries report the virtual BAR0 as read/write and sized to the virtual buffer.

## Dependencies

The file depends on virtio PCI admin legacy commands, virtio-net config layout, PCI runtime PM, generic VFIO PCI read/write/range helpers, and exported VFIO core I/O accessors. It is compiled only when legacy admin support is enabled.

## Integration Points

- `main.c` selects `virtiovf_vfio_pci_tran_lm_ops` when `virtiovf_support_legacy_io()` returns true.
- The selected ops route reads, writes, and BAR0 region info into this file.
- `vfio_pci_core_enable()` must run before `virtiovf_open_legacy_io()` so BAR maps exist for the notify BAR.
- AER reset handling in `main.c` calls `virtiovf_legacy_io_reset_done()`.

## Risks

The overlay modifies bytes after generic config reads, so partial reads and unaligned ranges must remain correct. BAR0 sizing assumes a power-of-two buffer and currently only supports virtio-net. Cached `pci_cmd` and `pci_base_addr_0` are virtual state and can diverge from hardware by design. Runtime PM and memory-enable checks around notify access must preserve the same safety as generic BAR I/O.

## Test and Build Signals

Build with `CONFIG_VIRTIO_VFIO_PCI_ADMIN_LEGACY`. Runtime signals include runtime detection only on supported virtio-net VFs with no BAR0, BAR0 region info showing the virtual size, patched transitional PCI IDs and revision, admin-command reads/writes for common/device config, notify writes reaching the real notify BAR, I/O decode rejection when the virtual command bit is clear, and reset clearing cached command state.
