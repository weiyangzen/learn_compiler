# Research: sources/linux/arch/alpha/kernel/core_cia.c

## Purpose
Implements CIA/PYXIS core-logic PCI config access, DMA window setup, TLB invalidation workarounds, and machine-check decoding.

## Important APIs/Data Structures
- Key callable entry points: `mk_conf_addr, conf_read, conf_write, cia_read_config, cia_write_config, cia_pci_tbi, cia_pci_tbi_try2, cia_prepare_tbia_workaround`.
- Important data structures: `pci_ops, pci_iommu_arena, (anonymous struct), pci_controller, resource, el_common`.
- Important macros/constants: `__EXTERN_INLINE, DEBUG_CONFIG, vip, CIA_BROKEN_TBIA_BASE, CIA_BROKEN_TBIA_SIZE, cia_save_srm_settings, cia_restore_srm_settings`.

## Control Flow
- Primary runtime entry points are `mk_conf_addr, conf_read, conf_write, cia_read_config, cia_write_config, cia_pci_tbi`; boot or subsystem code calls these to initialize or service the platform.
- Initialization is split into `__init` setup stages, so early boot constructs controller state and later paths use the installed hooks.
- Error flow distinguishes expected vs unexpected machine checks, clears hardware status first, then delegates to verbose decoders or common handlers.
- DMA/TLB maintenance flows flush or repopulate chipset translation state after mappings change.

## Dependencies
- Includes `asm/io.h`.
- Includes `asm/core_cia.h`.
- Includes `linux/types.h`.
- Includes `linux/pci.h`.
- Includes `linux/sched.h`.
- Includes `linux/init.h`.
- Includes `linux/memblock.h`.
- Includes `asm/ptrace.h`.

## Integration Points
- Installs behavior through the global `alpha_mv` machine-vector hooks, so other Alpha subsystems call into the selected chipset implementation indirectly.
- Connects to generic PCI probing via `struct pci_controller`, `struct pci_ops`, resource registration, and hose discovery.
- Feeds machine-check data into the shared Alpha error-reporting path via `process_mcheck_info` and related helpers.

## Risks
- Heavy inline assembly or PALcode coupling makes behavior sensitive to compiler constraints, calling conventions, and emulator/firmware differences.
- Machine-check handling must clear hardware status in the right order; mistakes can hide the original fault or trigger repeated exceptions.
- DMA window and TLB programming are hardware-specific; wrong masks or invalidation ordering can corrupt DMA or lock the chipset.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- Practical runtime signal is successful boot/probe on the matching Alpha platform, including PCI enumeration and clean machine-check handling.
