# Research: sources/linux/arch/alpha/kernel/core_t2.c

## Purpose
Implements T2 chipset PCI config access, DMA/direct-map windows, error clearing, and machine-check handling.

## Important APIs/Data Structures
- Key callable entry points: `mk_conf_addr, conf_read, conf_write, t2_read_config, t2_write_config, t2_direct_map_window1, t2_sg_map_window2, t2_save_configuration`.
- Important data structures: `(anonymous struct), pci_ops, pci_controller, resource, sable_cpu_csr, el_common`.
- Important macros/constants: `__EXTERN_INLINE, DEBUG_PRINT_INITIAL_SETTINGS, DEBUG_PRINT_FINAL_SETTINGS, T2_DIRECTMAP_2G, T2_ISA_SG_START, T2_ISA_SG_LENGTH, DEBUG_CONFIG, SIC_SEIC`.

## Control Flow
- Primary runtime entry points are `mk_conf_addr, conf_read, conf_write, t2_read_config, t2_write_config, t2_direct_map_window1`; boot or subsystem code calls these to initialize or service the platform.
- Initialization is split into `__init` setup stages, so early boot constructs controller state and later paths use the installed hooks.
- Error flow distinguishes expected vs unexpected machine checks, clears hardware status first, then delegates to verbose decoders or common handlers.
- DMA/TLB maintenance flows flush or repopulate chipset translation state after mappings change.

## Dependencies
- Includes `asm/io.h`.
- Includes `asm/core_t2.h`.
- Includes `linux/types.h`.
- Includes `linux/pci.h`.
- Includes `linux/sched.h`.
- Includes `linux/init.h`.
- Includes `asm/ptrace.h`.
- Includes `asm/delay.h`.

## Integration Points
- Connects to generic PCI probing via `struct pci_controller`, `struct pci_ops`, resource registration, and hose discovery.
- Feeds machine-check data into the shared Alpha error-reporting path via `process_mcheck_info` and related helpers.

## Risks
- Machine-check handling must clear hardware status in the right order; mistakes can hide the original fault or trigger repeated exceptions.
- DMA window and TLB programming are hardware-specific; wrong masks or invalidation ordering can corrupt DMA or lock the chipset.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- Practical runtime signal is successful boot/probe on the matching Alpha platform, including PCI enumeration and clean machine-check handling.
