# Research: sources/linux/arch/powerpc/include/asm/machdep.h

## Purpose
Defines `struct machdep_calls`, the master machine-description callback table for PowerPC platforms. It is the architecture’s central platform abstraction layer for boot, IRQs, PCI, RTC/NVRAM, machine check handling, power management, kexec, and many other platform hooks.

## Important APIs/Data Structures
The key data structure is `struct machdep_calls`, containing dozens of function pointers such as `probe`, `setup_arch`, `init_IRQ`, `get_irq`, `restart`, `panic`, `machine_check_exception`, `pci_get_legacy_ide_irq`, and many power-management/kexec hooks. Important support helpers are `define_machine(name)`, `machine_is(name)`, `log_error()`, and the `machine_*_initcall()` macro family.

## Control Flow
Runtime control flow begins very early: platform probe selects a `machdep_calls` instance, stores it in `ppc_md`/`machine_id`, and the rest of the architecture code dispatches through that table. The initcall macros add a second layer of control flow by conditionally running callbacks only when the named machine is active.

## Dependencies
Dependencies include many core kernel types, page protection definitions, initcall infrastructure, and platform-specific implementations of each callback. The header is kernel-only and foundational across the architecture tree.

## Integration Points
Its integration surface is enormous: PCI routing, power save, RTC access, machine-check recovery, reboot paths, DMA mask setup, suspend/resume, CPU probe/release, and legacy IDE IRQ mapping all route through this contract.

## Risks
Risk is high because the table is both broad and weakly typed by semantics rather than protocols. A platform can leave many hooks `NULL`, so callers must carefully honor the optionality documented in comments. Misusing `machine_is()` before `probe_machine()` is also explicitly guarded with a warning.

## Test/Build Signals
Build signals should include representative platform families and compile-time coverage for optional subsystems like PCI IOV, suspend, kexec, and memory hotplug. Runtime validation is platform-specific and should include boot probe, interrupt dispatch, reboot/shutdown, and any enabled machine-check or PCI hooks.
