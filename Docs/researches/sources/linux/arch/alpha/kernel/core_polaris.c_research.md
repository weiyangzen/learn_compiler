# Research: sources/linux/arch/alpha/kernel/core_polaris.c

## Purpose
Implements Polaris chipset init, PCI error clearing, and machine-check handling in a comparatively small core-logic driver.

## Important APIs/Data Structures
- Key callable entry points: `mk_conf_addr, polaris_read_config, polaris_write_config, polaris_init_arch, polaris_pci_clr_err, polaris_machine_check`.
- Important data structures: `pci_ops, pci_controller`.
- Important macros/constants: `__EXTERN_INLINE, DEBUG_CONFIG`.

## Control Flow
- Primary runtime entry points are `mk_conf_addr, polaris_read_config, polaris_write_config, polaris_init_arch, polaris_pci_clr_err, polaris_machine_check`; boot or subsystem code calls these to initialize or service the platform.
- Initialization is split into `__init` setup stages, so early boot constructs controller state and later paths use the installed hooks.
- Error flow distinguishes expected vs unexpected machine checks, clears hardware status first, then delegates to verbose decoders or common handlers.

## Dependencies
- Includes `asm/io.h`.
- Includes `asm/core_polaris.h`.
- Includes `linux/types.h`.
- Includes `linux/pci.h`.
- Includes `linux/sched.h`.
- Includes `linux/init.h`.
- Includes `asm/ptrace.h`.
- Includes `proto.h`.

## Integration Points
- Connects to generic PCI probing via `struct pci_controller`, `struct pci_ops`, resource registration, and hose discovery.
- Feeds machine-check data into the shared Alpha error-reporting path via `process_mcheck_info` and related helpers.

## Risks
- Machine-check handling must clear hardware status in the right order; mistakes can hide the original fault or trigger repeated exceptions.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- Practical runtime signal is successful boot/probe on the matching Alpha platform, including PCI enumeration and clean machine-check handling.
