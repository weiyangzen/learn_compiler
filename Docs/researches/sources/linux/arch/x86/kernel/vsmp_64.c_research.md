# Research: sources/linux/arch/x86/kernel/vsmp_64.c

## Purpose
This file contains x86_64 boot-time support for ScaleMP vSMP systems, including platform detection, control-register programming, and optional CPU-count capping when full vSMP support is not enabled.

## Important APIs/data structures
- `detect_vsmp_box()`, `is_vsmp_box()`: platform detection and cached status.
- `set_vsmp_ctl()`: reads and rewrites the vSMP control registers in PCI BAR space.
- `vsmp_cap_cpus()`: limits `setup_max_cpus` based on foundation topology when `CONFIG_X86_VSMP` is disabled.
- `vsmp_init()`: top-level entry point.

## Control flow
- `vsmp_init()` runs detection first and returns immediately on non-vSMP systems.
- On a detected system it optionally calls `vsmp_cap_cpus()` to restrict the kernel to CPUs on the first board unless the user already overrode `setup_max_cpus`.
- It then calls `set_vsmp_ctl()`, which maps the control BAR, logs capabilities/control values, clears a control bit that lets the vSMP foundation route interrupts optimally, optionally disables user IRQ-affinity control through `/proc`, writes the updated control value, and unmaps the BAR.
- When `CONFIG_PCI` is absent, all helpers devolve to empty stubs.

## Dependencies
- Early PCI config access, early ioremap/iounmap, APIC/IRQ setup globals, and x86 setup state.
- Detection relies on the ScaleMP vendor/device ID in PCI config space.

## Integration points
- Intended to run during architecture initialization before generic SMP policy fully settles.
- It influences global `setup_max_cpus` and `no_irq_affinity`, so its decisions affect CPU bring-up and IRQ-routing behavior beyond this file.

## Risks
- The code writes platform control registers very early; a wrong vendor match or BAR interpretation would be disruptive.
- CPU capping when `CONFIG_X86_VSMP` is unset is intentionally conservative and could hide CPUs unless explicitly overridden.
- `is_vsmp_box()` warns if queried before detection, showing ordering assumptions matter.

## Test/build signals
- Runtime logs print detected control register values and any CPU cap applied.
- Build behavior changes significantly with `CONFIG_PCI`, `CONFIG_SMP`, `CONFIG_PROC_FS`, and `CONFIG_X86_VSMP`.
