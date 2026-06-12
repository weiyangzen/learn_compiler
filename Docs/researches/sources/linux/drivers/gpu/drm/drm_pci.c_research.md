# Research: sources/linux/drivers/gpu/drm/drm_pci.c

## Purpose

This file contains the remaining PCI-specific DRM bus ID helper. It formats the unique legacy DRM master bus identifier for PCI-backed DRM devices.

## Important APIs/Data Structures

The public function is `drm_pci_set_busid(struct drm_device *dev, struct drm_master *master)`. The only local helper is `drm_get_pci_domain()`, which applies historical interface-version compatibility before returning a PCI domain.

The relevant state is `dev->dev`, which is converted to `struct pci_dev`, `dev->if_version`, and `master->unique` / `master->unique_len`.

## Control Flow

`drm_pci_set_busid()` converts the DRM device parent to a PCI device, formats a string of the form `pci:%04x:%02x:%02x.%d` with domain, bus, slot, and function, stores it in `master->unique`, and records its length. Allocation failure returns `-ENOMEM`; success returns zero.

`drm_get_pci_domain()` returns domain zero for historical userspace interface versions older than `0x10004` on non-alpha architectures. Otherwise it returns `pci_domain_nr()` for the PCI bus.

## Dependencies

The file depends on Linux PCI helpers, slab string allocation, and DRM device/master definitions. It includes DRM auth, driver, and print headers plus `drm_internal.h`, though the behavior is narrowly focused on PCI bus ID formatting.

## Integration Points

DRM master/open authentication paths use this helper when a PCI device needs a legacy unique bus identifier. The resulting string is userspace-visible ABI, so the compatibility behavior in `drm_get_pci_domain()` is part of the interface contract.

## Risks

The helper assumes `dev->dev` is a PCI device; using it on non-PCI DRM devices would make `to_pci_dev()` invalid. The historical domain-zero behavior is intentionally wrong for many architectures but must be preserved for old interface versions to avoid userspace regressions.

Callers own eventual cleanup of `master->unique`. Repeated calls without freeing the previous string would leak memory.

## Test/Build Signals

Build signals include successful compilation with PCI support and the DRM core headers. Runtime signals include stable legacy unique strings, correct nonzero PCI domains for interface versions at or above `0x10004`, domain zero for older non-alpha clients, and `-ENOMEM` propagation if allocation fails.
