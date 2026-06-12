# Research: sources/linux/arch/powerpc/include/asm/pci.h

## Purpose
Declares the higher-level PowerPC PCI policy layer above host-bridge internals: probing policy, legacy I/O mapping, OF scan helpers, dynamic PHB lifecycle, and DMA-ops setup.

## Important APIs/data structures
- Probe-mode constants `PCI_PROBE_NONE`, `PCI_PROBE_NORMAL`, and `PCI_PROBE_DEVTREE`.
- `pci_get_legacy_ide_irq()` delegates to `ppc_md` with a fallback IRQ mapping.
- `set_pci_dma_ops()` installs architecture DMA operations when PCI is enabled.
- Interfaces cover domain numbering, legacy read/write/mmap, bus claiming, resource survey, dynamic PHB creation/removal, OF scan helpers, and `pci_phys_mem_access_prot()`.

## Control flow
Platform code sets bridge-wide DMA ops, decides probing policy, optionally exposes legacy I/O and mmap behavior, and uses OF scan helpers to instantiate buses and devices from firmware data.

## Dependencies
Includes generic Linux PCI/DMA/scatterlist support plus `asm/machdep.h`, `asm/io.h`, and `asm/pci-bridge.h`.

## Integration points
Used by PowerPC PCI core code, platform setup, proc/sysfs PCI presentation, and dynamic PHB management.

## Risks
The file spans both generic policy and OF-specific enumeration. Incorrect probe policy or legacy mapping attributes can create subtle compatibility regressions.

## Test/build signals
Signals include PCI-enabled PowerPC builds, legacy PCI mmap/read/write coverage, OF enumeration, and dynamic PHB add/remove flows.
