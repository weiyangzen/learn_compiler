# Research: sources/linux/arch/alpha/kernel/sys_mikasa.c

## Purpose
Implements Alpha `Mikasa/Primo` board support, mainly for interrupt hardware control and PCI IRQ mapping on top of the CIA family support.

## Important APIs/Data Structures
- `struct alpha_machine_vector mikasa_primo_mv`: board descriptor.
- IRQ helpers: `mikasa_update_irq_hw`, `mikasa_enable_irq`, `mikasa_disable_irq`, `mikasa_device_interrupt`, `mikasa_init_irq`.
- PCI routing hook: `mikasa_map_irq`.

## Control Flow
Boot uses `mikasa_primo_mv` to attach CIA arch hooks plus this file's IRQ and PCI-routing code. `mikasa_init_irq` initializes mask state and can select an SRM dispatcher by writing `alpha_mv.device_interrupt`. Runtime vectors reach `mikasa_device_interrupt`, which decodes platform interrupt sources and forwards ISA interrupts to the shared path. PCI scan then calls `mikasa_map_irq` to assign Linux IRQ numbers.

## Dependencies
- Linux PCI/kernel headers and Alpha CIA/machine-check support.
- Shared hooks: `cia_init_arch`, `cia_init_pci`, `cia_kill_arch`, `cia_machine_check`, `common_init_rtc`, `srm_device_interrupt`, and `isa_device_interrupt`.
- Interrupt mask programming through Alpha low-level I/O helpers.

## Integration Points
- Machine-vector registration via `mikasa_primo_mv` and `ALIAS_MV(mikasa_primo)`.
- Generic IRQ and PCI layers invoke the installed callbacks during runtime and enumeration.

## Risks
- Board-specific vector decoding and IRQ tables have no generic correctness checks.
- Runtime swapping to `srm_device_interrupt` makes behavior firmware-sensitive.
- Limited scope of the file means failures show up as missing interrupts rather than explicit init errors.

## Test/Build Signals
- Must compile with CIA platform support.
- Runtime signals are successful Mikasa/Primo boot and correct ISA/PCI interrupt handling.
