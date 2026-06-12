# Research: sources/linux/arch/alpha/kernel/sys_eiger.c

## Purpose
Provides Alpha platform support for the `Eiger` system. The file specializes interrupt mask programming, interrupt dispatch, and PCI interrupt swizzling on top of the Tsunami I/O infrastructure.

## Important APIs/Data Structures
- `struct alpha_machine_vector eiger_mv`: registers the Eiger platform hooks.
- IRQ helpers: `eiger_update_irq_hw`, `eiger_enable_irq`, `eiger_disable_irq`, `eiger_device_interrupt`, `eiger_srm_device_interrupt`, `eiger_init_irq`.
- PCI hooks: `eiger_map_irq`, `eiger_swizzle`.

## Control Flow
During boot, `eiger_mv` supplies `init_irq`, `pci_map_irq`, and `pci_swizzle`. `eiger_init_irq` initializes the interrupt hardware and, when SRM is active, rewires `alpha_mv.device_interrupt` to the SRM path. After boot, incoming vectors are decoded by `eiger_device_interrupt` or `eiger_srm_device_interrupt`, with ISA interrupts handed to the shared ISA path and PCI sources routed through Eiger's tables. PCI bus enumeration later asks `eiger_swizzle` and `eiger_map_irq` to derive Linux IRQs from slot and pin metadata.

## Dependencies
- Uses Linux PCI/IRQ/kernel headers plus Alpha Tsunami support and shared machine-check helpers.
- Depends on shared routines such as `common_init_rtc`, `common_init_pci`, `tsunami_init_arch`, `tsunami_machine_check`, and `tsunami_kill_arch`.
- Relies on `alpha_using_srm` and global `alpha_mv` mutation for firmware-dependent behavior.

## Integration Points
- Integrated entirely through `eiger_mv` and `ALIAS_MV(eiger)`.
- Generic PCI setup consumes the map/swizzle hooks.
- Generic IRQ handling invokes the installed chip methods and interrupt dispatcher.

## Risks
- Incorrect Eiger slot/pin tables would misroute device interrupts with little compile-time visibility.
- SRM-specific dispatch adds a second interrupt decode path that can drift from the native path.
- Like other Alpha board files, correctness depends on exact hardware vector encodings that are hard to exercise in automated tests.

## Test/Build Signals
- Build success requires Tsunami/Alpha support symbols to resolve.
- Runtime signals are successful Eiger boot, working ISA fallback, and stable PCI interrupt delivery under both SRM and non-SRM firmware.
