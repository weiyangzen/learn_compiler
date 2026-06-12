# Research: sources/linux/arch/mips/pci/pci-lantiq.h

## Purpose
This header exposes the minimal cross-file interface for the Lantiq PCI host implementation. It gives the config-space ops implementation access to the mapped configuration aperture and declares the platform-specific read/write callbacks used by the host controller.

## Important APIs/data structures
- `extern __iomem void *ltq_pci_mapped_cfg`: shared base address for configuration cycles.
- `ltq_pci_read_config_dword()` / `ltq_pci_write_config_dword()`: prototypes for the Lantiq PCI config-space ops.

## Control flow
There is no executable logic in the header. It exists so `pci-lantiq.c` can populate `struct pci_ops` with function declarations that are implemented elsewhere and so those implementations can access the common config-space mapping.

## Dependencies
- Linux `__iomem` typing and PCI core types through includers.
- Companion implementation files for the declared read/write functions.

## Integration points
- Included by `pci-lantiq.c` when assembling the platform `pci_ops`.
- Intended for the Lantiq PCI ops source, which uses `ltq_pci_mapped_cfg` as the hardware access base.

## Risks
- The header relies on external initialization order: `ltq_pci_mapped_cfg` must be set before any config-space accessors run.
- Only dword-named accessors are declared even though the ops signatures support arbitrary widths, so callers must trust the implementation to handle subword accesses correctly.

## Test/build signals
- Build success confirms signature agreement between the host-bridge source and the ops implementation.
- Runtime correctness is indirectly visible through successful PCI enumeration after `ltq_pci_probe()` maps the config aperture.
