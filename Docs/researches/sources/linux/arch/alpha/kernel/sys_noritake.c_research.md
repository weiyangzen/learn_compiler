# Research: sources/linux/arch/alpha/kernel/sys_noritake.c

## Purpose
Implements Alpha `Noritake/Primo` platform support. The file specializes interrupt control, SRM-aware dispatch, and PCI IRQ swizzling/mapping over the CIA-based platform layer.

## Important APIs/Data Structures
- `struct alpha_machine_vector noritake_primo_mv`: machine-vector descriptor.
- IRQ control and dispatch: `noritake_update_irq_hw`, `noritake_enable_irq`, `noritake_disable_irq`, `noritake_device_interrupt`, `noritake_srm_device_interrupt`, `noritake_init_irq`.
- PCI routing: `noritake_map_irq`, `noritake_swizzle`.

## Control Flow
Early boot enters `noritake_init_irq`, which programs interrupt masks and can replace the dispatcher with `noritake_srm_device_interrupt` under SRM. Runtime interrupts are decoded by the native or SRM path, with ISA requests forwarded to the shared ISA helper. During PCI probe, `noritake_swizzle` normalizes bridge pin rotation and `noritake_map_irq` converts slot/pin values into Linux IRQs.

## Dependencies
- Linux PCI/kernel headers and Alpha CIA support, machine-check, and SRM state.
- Shared helpers: `cia_init_arch`, `cia_init_pci`, `cia_kill_arch`, `cia_machine_check`, `common_init_rtc`, `isa_device_interrupt`.

## Integration Points
- Integrated through `noritake_primo_mv` and `ALIAS_MV(noritake_primo)`.
- Hooks into generic PCI and IRQ layers through the machine vector.

## Risks
- Maintaining separate native and SRM interrupt paths increases divergence risk.
- Interrupt and swizzle tables are board-specific and not self-validating.
- Secondary-bus swizzle handling can fail only with certain bridge/device layouts.

## Test/Build Signals
- Build requires CIA platform support and the Noritake vector.
- Runtime signals are correct PCI enumeration, bridge swizzle behavior, and interrupt delivery on Noritake-class hardware.
