# Research: sources/linux/arch/alpha/kernel/core_titan.c

## Purpose
Implements Titan/Pachip discovery, MMIO mapping rules, DMA TBI, VGA/AGP support, and teardown logic.

## Important APIs/Data Structures
- Key callable entry points: `mk_tig_addr, titan_read_tig, titan_write_tig, mk_conf_addr, titan_read_config, titan_write_config, titan_pci_tbi, titan_query_agp`.
- Important data structures: `(anonymous struct), pci_controller, pci_ops, vm_struct, titan_agp_aperture, pci_iommu_arena`.
- Important macros/constants: `__EXTERN_INLINE, DEBUG_CONFIG`.

## Control Flow
- Primary runtime entry points are `mk_tig_addr, titan_read_tig, titan_write_tig, mk_conf_addr, titan_read_config, titan_write_config`; boot or subsystem code calls these to initialize or service the platform.
- Initialization is split into `__init` setup stages, so early boot constructs controller state and later paths use the installed hooks.
- DMA/TLB maintenance flows flush or repopulate chipset translation state after mappings change.

## Dependencies
- Includes `asm/io.h`.
- Includes `asm/core_titan.h`.
- Includes `linux/module.h`.
- Includes `linux/types.h`.
- Includes `linux/pci.h`.
- Includes `linux/sched.h`.
- Includes `linux/init.h`.
- Includes `linux/vmalloc.h`.

## Integration Points
- Connects to generic PCI probing via `struct pci_controller`, `struct pci_ops`, resource registration, and hose discovery.

## Risks
- DMA window and TLB programming are hardware-specific; wrong masks or invalidation ordering can corrupt DMA or lock the chipset.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- Practical runtime signal is successful boot/probe on the matching Alpha platform, including PCI enumeration and clean machine-check handling.
