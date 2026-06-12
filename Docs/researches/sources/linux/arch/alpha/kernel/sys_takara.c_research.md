# Research: sources/linux/arch/alpha/kernel/sys_takara.c

## Purpose
Implements Alpha `Takara` board support. It manages interrupt hardware programming, SRM-aware interrupt dispatch, distinct PCI IRQ mapping for SRM and native modes, and board-specific swizzling over the CIA base.

## Important APIs/Data Structures
- `struct alpha_machine_vector takara_mv`.
- IRQ helpers: `takara_update_irq_hw`, `takara_enable_irq`, `takara_disable_irq`, `takara_device_interrupt`, `takara_srm_device_interrupt`, `takara_init_irq`.
- PCI routing hooks: `takara_map_irq_srm`, `takara_map_irq`, `takara_swizzle`, `takara_init_pci`.

## Control Flow
Early init programs interrupt masks in `takara_init_irq` and may redirect `alpha_mv.device_interrupt` to the SRM dispatcher. `takara_init_pci` selects the SRM-specific IRQ mapper when firmware is active before entering `cia_init_pci`. During PCI scan, devices flow through `takara_swizzle` and the selected mapper. Runtime interrupts are decoded by the native or SRM path, with ISA vectors handed to the generic ISA helper.

## Dependencies
- Linux PCI/kernel headers and Alpha CIA support.
- Shared hooks: `cia_init_arch`, `cia_init_pci`, `cia_kill_arch`, `cia_machine_check`, `common_init_rtc`, and `isa_device_interrupt`.
- SRM state drives both interrupt dispatch and PCI IRQ mapping selection.

## Integration Points
- Registered through `takara_mv` and `ALIAS_MV(takara)`.
- The PCI core indirectly observes firmware mode because `takara_init_pci` mutates `alpha_mv.pci_map_irq`.
- IRQ core uses the installed enable/disable operations.

## Risks
- Having two IRQ-mapping algorithms for the same board increases the chance of firmware-mode-specific bugs.
- Warning paths in `takara_swizzle` indicate unsupported topology cases that may degrade to partial functionality rather than hard failure.
- Board interrupt tables are static and not discoverable from hardware at runtime.

## Test/Build Signals
- Build success requires CIA support and Takara vector registration.
- Runtime validation is correct PCI enumeration and working device interrupts in both SRM and native setups.
