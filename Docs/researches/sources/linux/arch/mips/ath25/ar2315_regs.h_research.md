# Research: sources/linux/arch/mips/ath25/ar2315_regs.h

## Purpose
This header defines the AR2315-family interrupt numbers, address map, reset/clock register offsets, and bitfield macros needed by the low-level ath25 support code.

## Important APIs/Data Structures
- IRQ definitions such as `AR2315_IRQ_MISC`, `AR2315_IRQ_WLAN0`, and `AR2315_MISC_IRQ_*`.
- Physical base addresses for SPI flash, WLAN, SDRAM control, reset control, UART, and PCI windows.
- Reset, endian, interrupt, watchdog, AHB error, and PLL/clock-control bitfields.
- Utility field naming conventions consumed via `ATH25_REG_MS()` in `devices.h`.

## Control Flow
The header itself has no control flow. It encodes the register contract that `ar2315.c`, early printk code, and PCI setup logic follow.

## Dependencies
- Included by AR2315-family source files.
- Assumes the `ATH25_REG_MS()` extraction helper and MIPS IRQ base constants are available to consumers.

## Integration Points
This file is the source of truth for MMIO offsets and bit masks used across AR2315-family boot, timing, interrupt, and PCI code.

## Risks
- Macro errors here would propagate into every hardware access path.
- Some comments indicate partially verified values, such as the `0x91` device ID case in `ar2315.c`, so not every definition is equally well validated.

## Test/Build Signals
- Primarily build-time inclusion and successful use by `ar2315.c` and `early_printk.c`.
- Runtime validation depends on correct device detection, IRQ routing, and clock setup.
