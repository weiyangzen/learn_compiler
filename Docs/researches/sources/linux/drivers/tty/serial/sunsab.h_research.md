# Research: sources/linux/drivers/tty/serial/sunsab.h

## Purpose
This header defines the Siemens SAB82532 asynchronous register layout and bit masks used by the `sunsab.c` serial driver. It models read-only, write-only, and read/write register views over the same MMIO channel.

## Important APIs and Data Structures
The main data structures are `struct sab82532_async_rd_regs`, `struct sab82532_async_wr_regs`, `struct sab82532_async_rw_regs`, and `union sab82532_async_regs`. `union sab82532_irq_status` packs ISR0 and ISR1 into a single status word. The rest of the file defines IRQ flag bits, FIFO status bits, STAR, CMDR, MODE, TIMR, DAFO, RFC, CCR, VSTR, GIS, IPC, ISR, IMR, PIS, and CCR4 masks.

## Control Flow
The header has no executable flow. `sunsab.c` uses the union views to choose the correct register access path: receive FIFO and status through `r`, transmit FIFO and command/mask writes through `w`, and cached configuration through `rw`. Interrupt handling decodes ISR0/ISR1 masks, startup writes CCR/MODE/RFC/IMR fields, and termios conversion programs DAFO and baud-rate generator bits.

## Dependencies
The header depends only on fixed-width `u8` types provided by included kernel headers in the implementation. Its definitions are tightly coupled to the SAB82532 hardware manual and to the byte-oriented MMIO access pattern in `sunsab.c`.

## Integration Points
The header is included by `sunsab.c` and provides the ABI between the driver and the SAB82532 chip. The union size is also used for per-channel mapping offsets and iounmap sizes during probe and removal.

## Risks
Register layout padding must match the hardware exactly; any offset drift would send commands to the wrong register. Read/write aliases make it easy to use the wrong view for a register. Some bit names represent active-low hardware signals, especially modem bits, so call sites must invert where needed. The IRQ status packing assumes ISR0 in the low byte and ISR1 in the high byte, matching the driver's read/ignore mask encoding.

## Test and Build Signals
Build signals are successful inclusion from `sunsab.c` and no missing bit definitions. Runtime validation is indirect: correct SAB chip version reads, FIFO commands, interrupt mask/status handling, termios data-format programming, modem control, and two-channel mapping using `sizeof(union sab82532_async_regs)`.
