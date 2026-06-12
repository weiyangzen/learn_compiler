# Research: sources/linux/arch/sparc/kernel/of_device_64.c

## Purpose
This file is the sparc64 counterpart to OF device scanning. It builds `platform_device` objects from the Open Firmware tree, translates resources and interrupts across SPARC-specific bus types, and exposes sparc64-specific `of_ioremap()`/`of_iounmap()` helpers.

## Important APIs and Data Structures
- Mapping helpers: `of_ioremap()` and `of_iounmap()`.
- Bus translators for PCI, Simba, SBUS, FHC/Central, and default buses in `of_busses[]`.
- Resource/IRQ builders: `build_one_resource()`, `build_device_resources()`, `apply_interrupt_map()`, `pci_irq_swizzle()`, `build_one_device_irq()`.
- Tree walk: `scan_one_device()`, `scan_tree()`, `scan_of_devices()`.

## Control Flow
`scan_of_devices()` runs at `postcore_initcall()`, creates a root platform device, and recursively scans descendants. Each node gets its resources translated upward through the bus hierarchy. sparc64 has more bus-specific exceptions than the 32-bit path: Simba bridges can pass ranges through differently, PCI bridges without `ranges` can still be handled, hypervisor systems mask off high address bits, and large resource counts are capped at `PROMREG_MAX`.

Interrupt handling is also richer. `apply_interrupt_map()` walks OF `interrupt-map` data, with a fallback for controllers that behave as translators without a matching entry. `pci_irq_swizzle()` implements UltraSPARC-specific bridge swizzling rules. The resulting IRQ numbers are stored in `archdata.irqs[]` during device creation.

## Dependencies
- Shared helpers from `of_device_common.h`.
- Generic OF address/IRQ/platform-device layers.
- SPARC-specific constants such as `tlb_type == hypervisor` and PROM register limits.

## Integration Points
- Populates the platform-device tree used by sparc64 on-board drivers.
- Exports `of_ioremap()` and `of_iounmap()` for other sparc64 code.
- Works with `of_device_common.c` for address/IRQ helper APIs.

## Risks
- The interrupt-map traversal and fallback logic encode platform quirks; wrong matching can silently attach devices to incorrect IRQs.
- Resource translation has several firmware-specific escape hatches, especially around Simba and missing `ranges`.
- Directly returning physical addresses from `of_ioremap()` means callers must already understand sparc64's non-MMU I/O conventions.

## Test/Build Signals
- Activated by `postcore_initcall(scan_of_devices)` and optional `of_debug=` boot logging.
- `EXPORT_SYMBOL(of_ioremap)` and `EXPORT_SYMBOL(of_iounmap)` indicate external consumers.
- Successful enumeration of on-board sparc64 devices and correct interrupt routing are the operative validation signals.
