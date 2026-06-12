# Research: sources/linux/arch/alpha/kernel/core_mcpcia.c

## Purpose
Implements MCPCIA hose probing/startup, DMA TBI, and machine-check decode/reporting for that chipset family.

## Important APIs/Data Structures
- Key callable entry points: `conf_read, conf_write, mk_conf_addr, mcpcia_read_config, mcpcia_write_config, mcpcia_pci_tbi, mcpcia_probe_hose, mcpcia_new_hose`.
- Important data structures: `pci_controller, pci_ops, resource, el_common_EV5_uncorrectable_mcheck, el_common, IOD_subpacket`.
- Important macros/constants: `__EXTERN_INLINE, DEBUG_CFG`.

## Control Flow
- Primary runtime entry points are `conf_read, conf_write, mk_conf_addr, mcpcia_read_config, mcpcia_write_config, mcpcia_pci_tbi`; boot or subsystem code calls these to initialize or service the platform.
- Initialization is split into `__init` setup stages, so early boot constructs controller state and later paths use the installed hooks.
- Error flow distinguishes expected vs unexpected machine checks, clears hardware status first, then delegates to verbose decoders or common handlers.
- DMA/TLB maintenance flows flush or repopulate chipset translation state after mappings change.

## Dependencies
- Includes `asm/io.h`.
- Includes `asm/core_mcpcia.h`.
- Includes `linux/types.h`.
- Includes `linux/pci.h`.
- Includes `linux/sched.h`.
- Includes `linux/init.h`.
- Includes `linux/delay.h`.
- Includes `asm/ptrace.h`.

## Integration Points
- Connects to generic PCI probing via `struct pci_controller`, `struct pci_ops`, resource registration, and hose discovery.
- Feeds machine-check data into the shared Alpha error-reporting path via `process_mcheck_info` and related helpers.

## Risks
- Machine-check handling must clear hardware status in the right order; mistakes can hide the original fault or trigger repeated exceptions.
- DMA window and TLB programming are hardware-specific; wrong masks or invalidation ordering can corrupt DMA or lock the chipset.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- Practical runtime signal is successful boot/probe on the matching Alpha platform, including PCI enumeration and clean machine-check handling.
