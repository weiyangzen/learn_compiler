# Research: sources/linux/arch/alpha/kernel/sys_sx164.c

## Purpose
Provides Alpha `SX164` support, combining board-specific IRQ setup, PCI routing, PCI init, and architecture init tweaks on top of the CIA/Pyxis base.

## Important APIs/Data Structures
- `struct alpha_machine_vector sx164_mv`: board descriptor.
- Hooks: `sx164_init_irq`, `sx164_map_irq`, `sx164_init_pci`, `sx164_init_arch`.

## Control Flow
Boot reaches `sx164_init_arch`, which layers SX164 adjustments on top of `pyxis_init_arch`. `sx164_init_irq` can switch the dispatcher to `srm_device_interrupt` when SRM is present. PCI initialization chains through `cia_init_pci`, and PCI bus enumeration uses `sx164_map_irq` to assign interrupt lines. Runtime interrupts otherwise use the Pyxis device interrupt path from the machine vector.

## Dependencies
- Linux PCI/kernel headers and Alpha CIA/Pyxis support.
- Shared hooks: `cia_machine_check`, `pyxis_device_interrupt`, `pyxis_init_arch`, `cia_init_pci`, `cia_kill_arch`, `common_init_rtc`, and `srm_device_interrupt`.

## Integration Points
- Machine-vector registration through `sx164_mv` and `ALIAS_MV(sx164)`.
- PCI core uses the board-specific map hook.
- Early architecture init is customized through the machine vector.

## Risks
- Most behavior is inherited, so the main risk is subtle board-override mismatch rather than a fully isolated implementation.
- SRM-specific dispatch changes runtime interrupt semantics from the default Pyxis path.
- Board routing tables are compact and hardware-specific, so errors may only show up with certain cards.

## Test/Build Signals
- Build needs CIA/Pyxis support.
- Runtime evidence includes successful SX164 boot, correct PCI IRQ mapping, and working interrupts under both firmware modes.
