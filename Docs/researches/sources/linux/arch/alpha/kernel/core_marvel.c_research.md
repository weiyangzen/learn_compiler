# Research: sources/linux/arch/alpha/kernel/core_marvel.c

## Purpose
Implements Marvel/IO7 discovery, hose setup, RTC/MMIO helpers, PCI config/DMA operations, VGA selection, and AGP plumbing.

## Important APIs/Data Structures
- Key callable entry points: `mk_resource_name, marvel_next_io7, marvel_find_io7, alloc_io7, io7_clear_errors, io7_init_hose, marvel_init_io7, marvel_io7_present`.
- Important data structures: `io7, pci_controller, io7_port, pci_ops, marvel_rtc_access_info, vm_struct`.
- Important macros/constants: `__EXTERN_INLINE, DEBUG_CONFIG, __marvel_is_port_kbd, __marvel_is_port_rtc`.

## Control Flow
- Primary runtime entry points are `mk_resource_name, marvel_next_io7, marvel_find_io7, alloc_io7, io7_clear_errors, io7_init_hose`; boot or subsystem code calls these to initialize or service the platform.
- Initialization is split into `__init` setup stages, so early boot constructs controller state and later paths use the installed hooks.
- DMA/TLB maintenance flows flush or repopulate chipset translation state after mappings change.

## Dependencies
- Includes `asm/io.h`.
- Includes `asm/core_marvel.h`.
- Includes `linux/types.h`.
- Includes `linux/pci.h`.
- Includes `linux/sched.h`.
- Includes `linux/init.h`.
- Includes `linux/vmalloc.h`.
- Includes `linux/mc146818rtc.h`.

## Integration Points
- Connects to generic PCI probing via `struct pci_controller`, `struct pci_ops`, resource registration, and hose discovery.

## Risks
- Heavy inline assembly or PALcode coupling makes behavior sensitive to compiler constraints, calling conventions, and emulator/firmware differences.
- DMA window and TLB programming are hardware-specific; wrong masks or invalidation ordering can corrupt DMA or lock the chipset.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- Practical runtime signal is successful boot/probe on the matching Alpha platform, including PCI enumeration and clean machine-check handling.
