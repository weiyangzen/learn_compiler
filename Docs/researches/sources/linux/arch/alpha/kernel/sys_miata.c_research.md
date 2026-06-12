# Research: sources/linux/arch/alpha/kernel/sys_miata.c

## Purpose
Handles Alpha `Miata` platform support. It focuses on SRM-aware interrupt dispatch, Miata-specific PCI IRQ mapping and swizzling, PCI init, and shutdown handling on top of the CIA/Pyxis infrastructure.

## Important APIs/Data Structures
- `struct alpha_machine_vector miata_mv`: machine-vector registration for Miata.
- Interrupt hooks: `miata_srm_device_interrupt`, `miata_init_irq`.
- PCI routing hooks: `miata_map_irq`, `miata_swizzle`, plus slot labels such as `CID0`, `CID1`, and `EIDE` embedded in the routing tables.
- Platform lifecycle hooks: `miata_init_pci`, `miata_kill_arch`.

## Control Flow
At boot, `miata_init_irq` initializes IRQ state and can replace the default dispatcher with `miata_srm_device_interrupt` when SRM firmware is active. Once the PCI bus is scanned, `miata_swizzle` and `miata_map_irq` translate device topology into Linux IRQs. `miata_init_pci` delegates to CIA PCI init, and `miata_kill_arch` participates in reboot/poweroff teardown by chaining into CIA shutdown behavior.

## Dependencies
- Linux PCI/kernel/reboot headers and Alpha CIA/Pyxis support.
- Shared Alpha helpers: `pyxis_device_interrupt`, `pyxis_init_arch`, `cia_init_pci`, `cia_kill_arch`, `cia_machine_check`, and `common_init_rtc`.
- SRM state through `alpha_using_srm` and global `alpha_mv`.

## Integration Points
- Integrated via `miata_mv` and `ALIAS_MV(miata)`.
- PCI core consumes `miata_map_irq` and `miata_swizzle`.
- Shutdown and reboot flows reach `miata_kill_arch`.

## Risks
- Slot/pin routing is table-driven and easy to get wrong for secondary bridges.
- SRM interrupt support introduces a firmware-specific path distinct from the Pyxis native path.
- The board-specific reboot/shutdown path can regress only on physical hardware.

## Test/Build Signals
- Build success needs CIA/Pyxis platform code and Miata vector registration.
- Runtime validation is a Miata boot with correct PCI IRQ assignments, SRM interrupt delivery where applicable, and clean reboot behavior.
