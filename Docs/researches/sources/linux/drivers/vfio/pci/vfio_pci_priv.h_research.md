# Research: sources/linux/drivers/vfio/pci/vfio_pci_priv.h

## Purpose

This private header ties the VFIO PCI core implementation files together. It defines internal capability-map markers, the ioeventfd bookkeeping structure, and prototypes or stubs for config, interrupt, BAR I/O, power, IGD, zPCI, and dmabuf helpers.

## Important APIs and Data Structures

- `PCI_CAP_ID_INVALID` marks config-space bytes that default to raw access.
- `PCI_CAP_ID_INVALID_VIRT` marks config-space bytes that default to virtual-only access.
- `VFIO_PCI_IOEVENTFD_MAX` caps ioeventfd registrations per device.
- `struct vfio_pci_ioeventfd` stores a BAR write trigger, mapped address, data payload, region position, width, memory-decode check flag, and virqfd handle.
- Function prototypes expose INTx masking, IRQ ioctl dispatch, config access, BAR/VGA access, ioeventfd registration, permission-bit lifecycle, config lifecycle, power helpers, memory-lock helpers, IGD helpers, zPCI helpers, and dmabuf helpers.
- Conditional inline stubs return `-EINVAL`, `-ENODEV`, or `-ENOTTY` when optional features are disabled.

## Control Flow

The header itself has no runtime control flow, but it defines the compile-time shape of the subsystem. Optional features are selected with `CONFIG_VFIO_PCI_VGA`, `CONFIG_VFIO_PCI_IGD`, `CONFIG_VFIO_PCI_ZDEV_KVM`, and `CONFIG_VFIO_PCI_DMABUF`. When disabled, callers can still compile against the same helper names and receive no-op or not-supported behavior.

## Dependencies

It depends on `linux/vfio_pci_core.h` for `struct vfio_pci_core_device`, VFIO PCI region types, and shared core declarations. Several prototypes require PCI, eventfd, user pointer, and VFIO info-cap types already made visible through included kernel headers.

## Integration Points

Every C file in this subset includes or depends on this header for internal linkage. `vfio_pci_core.c` consumes the optional stubs to keep feature dispatch simple. `vfio_pci_config.c`, `vfio_pci_intrs.c`, `vfio_pci_rdwr.c`, `vfio_pci_igd.c`, `vfio_pci_zdev.c`, and `vfio_pci_dmabuf.c` each provide implementations declared here.

## Risks

Because this header is the private contract, signature drift between declarations and definitions breaks the whole VFIO PCI core. Stub return codes are part of caller behavior; changing them can alter userspace-visible feature probing. The config marker values must remain outside valid capability IDs or config-space dispatch can route a byte range through the wrong access policy.

## Test and Build Signals

Useful signals are all configuration combinations for optional VFIO PCI features. Minimal builds should compile with VGA, IGD, zPCI, and dmabuf disabled and still expose sane not-supported behavior. Full builds should link every declared implementation and avoid duplicate or missing symbol errors.
