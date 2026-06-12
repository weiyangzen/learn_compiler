# Research: sources/linux/drivers/comedi/drivers/addi_watchdog.c

## Purpose
This file implements a reusable Comedi watchdog subdevice for ADDI-DATA boards that expose a generic TCW-compatible watchdog register block.

## Important APIs/Data Structures
- `struct addi_watchdog_private`: stores watchdog I/O base and cached control word.
- `addi_watchdog_insn_config()`: arms or disarms the watchdog using `INSN_CONFIG_ARM` and `INSN_CONFIG_DISARM`.
- `addi_watchdog_insn_read()`: reads watchdog status.
- `addi_watchdog_insn_write()`: “pings” the watchdog by toggling the trigger bit.
- Exported helpers: `addi_watchdog_reset(unsigned long iobase)` and `addi_watchdog_init(struct comedi_subdevice *s, unsigned long iobase)`.

## Control Flow
Boards call `addi_watchdog_init()` during attach to convert an ordinary `comedi_subdevice` slot into a one-channel writable timer-style subdevice with config, read, and write handlers. Userspace arms the watchdog by sending `INSN_CONFIG_ARM` with a reload value; the driver caches the enable control bit, programs the reload register, and logs the approximate timeout based on a fixed 20 ms tick. Disarm clears the cached control word and writes zero to the control register. `insn_write` checks that the watchdog is armed, then retriggers it by writing `ADDI_TCW_CTRL_TRIG` alongside the cached control bits. `addi_watchdog_reset()` is a lower-level helper used by parent drivers to clear control and reload registers directly during reset or detach.

## Dependencies
- Shared TCW register definitions from `addi_tcw.h`.
- Core Comedi helper `comedi_alloc_spriv()`.
- Linux logging helpers via `dev_info()` and `dev_warn()`.

## Integration Points
Several ADDI-DATA board drivers in this subset delegate watchdog subdevice creation and reset to this module instead of duplicating the logic. The exported symbols make it a shared helper module selected separately in the local makefile.

## Risks
- Timeout reporting assumes a fixed 20 ms time base; if a board’s watchdog block differs, the informational timeout message would be misleading.
- `insn_write` refuses to ping a disabled watchdog, so callers must arm first.
- The implementation exposes only a minimal watchdog interface, not board-specific warning or status-detail semantics.

## Test/Build Signals
- Successful linkage into drivers like `addi_apci_1516.c`, `addi_apci_2032.c`, and `addi_apci_2200.c` is a primary build signal.
- Runtime signals include a timeout message on arm, `-EINVAL` on ping while disarmed, and clean zeroing through `addi_watchdog_reset()`.
