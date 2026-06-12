# Research: sources/linux/arch/alpha/kernel/sys_ruffian.c

## Purpose
Implements Alpha `Ruffian` board support. The file handles IRQ setup, a custom RTC path, shutdown behavior, PCI IRQ routing/swizzling, and memory-bank sizing helpers.

## Important APIs/Data Structures
- `struct alpha_machine_vector ruffian_mv`: Ruffian machine vector.
- Hooks: `ruffian_init_irq`, `ruffian_init_rtc`, `ruffian_kill_arch`, `ruffian_map_irq`, `ruffian_swizzle`.
- Memory helper: `ruffian_get_bank_size`.

## Control Flow
Boot uses `ruffian_mv` to install Pyxis/CIA architecture hooks plus Ruffian's IRQ and RTC initialization. `ruffian_init_rtc` replaces the standard Alpha RTC path with board-specific timer setup. PCI enumeration uses `ruffian_swizzle` and `ruffian_map_irq` to assign interrupt lines. Shutdown/reboot reaches `ruffian_kill_arch`, which chains into CIA teardown while preserving Ruffian-specific handling.

## Dependencies
- Linux I/O port and timing headers plus Alpha CIA/Pyxis support.
- Shared helpers: `pyxis_device_interrupt`, `pyxis_init_arch`, `cia_init_pci`, `cia_kill_arch`, `cia_machine_check`.
- Hardware timer and memory-controller details accessed through low-level I/O.

## Integration Points
- `ruffian_mv` plugs into Alpha platform selection via `ALIAS_MV(ruffian)`.
- Generic PCI code depends on Ruffian's swizzle and IRQ mapping hooks.
- The custom RTC hook integrates with arch time initialization rather than using `common_init_rtc`.

## Risks
- Custom RTC initialization makes timekeeping/interrupt bugs Ruffian-specific and easy to miss.
- `ruffian_get_bank_size` suggests board-local memory probing assumptions that may not generalize across firmware revisions.
- IRQ routing failures would present as board-only PCI device instability.

## Test/Build Signals
- Build success requires CIA/Pyxis support.
- Runtime signals are working timer interrupts, proper PCI IRQ routing, and clean reboot on Ruffian hardware.
