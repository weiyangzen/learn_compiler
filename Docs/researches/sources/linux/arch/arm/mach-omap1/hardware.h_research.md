# Research: sources/linux/arch/arm/mach-omap1/hardware.h

## Purpose
Large OMAP1 hardware-definition header. It centralizes register addresses, common physical/virtual mapping helpers, timer/watchdog/interrupt constants, and a few inline chip-select helpers used by board and core support code.

## Important APIs/Data Structures
- `OMAP1_IO_OFFSET` and `OMAP1_IO_ADDRESS(pa)`: core physical-to-virtual conversion macros used throughout the OMAP1 sources.
- Inline helpers `omap_cs0m_phys()` and `omap_cs3_phys()` that derive flash chip-select mapping from `EMIFS_CONFIG`.
- Register blocks and offsets for interrupts, timers, TIPB, MPUI, watchdog, LPG, DSP, and more.

## Control Flow
- No runtime flow besides the two inline chip-select helpers, which read `EMIFS_CONFIG` and return board-dependent physical addresses.

## Dependencies
- Includes `omap1-io.h`, `omap1-soc.h`, `tc.h`, and `serial.h`.
- Consumed widely across this subset by board files, IRQ code, DMA, OCPI, and raw I/O helpers.

## Integration Points
- Supplies the address and bit definitions that let generic helper code manipulate OMAP1 hardware without scattering magic constants.
- The chip-select helpers are used by flash/CF board code to adapt to boot-mode remapping.

## Risks
- This header is a single source of truth for many raw addresses; stale constants would create broad, difficult-to-debug failures.
- Because many users perform direct register I/O through these macros, there is little abstraction barrier against misuse.

## Test/Build Signals
- Build signal is widespread successful inclusion by OMAP1 core and board files.
- Runtime signals are correct address translation, interrupt handling, chip-select mapping, and timer/watchdog register access across the platform.
