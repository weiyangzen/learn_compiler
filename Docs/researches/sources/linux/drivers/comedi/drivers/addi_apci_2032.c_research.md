# Research: sources/linux/drivers/comedi/drivers/addi_apci_2032.c

## Purpose
This driver supports the ADDI-DATA APCI-2032 digital output board. Besides 32 digital outputs and a watchdog, it exposes an optional interrupt-reporting subdevice for board error/status signals.

## Important APIs/Data Structures
- Register block for DO, interrupt control/status, board status, and watchdog.
- `struct apci2032_int_private`: per-subdevice async state with spinlock, active flag, and enabled interrupt-source mask.
- Output path: `apci2032_do_insn_bits()`.
- Interrupt path: `apci2032_int_insn_bits()`, `apci2032_int_cmdtest()`, `apci2032_int_cmd()`, `apci2032_int_cancel()`, `apci2032_int_stop()`, `apci2032_interrupt()`.
- Shared watchdog helpers: `addi_watchdog_init()` and `addi_watchdog_reset()`.

## Control Flow
Attach enables PCI BAR1, resets outputs and watchdog state, optionally installs a shared IRQ, and allocates three subdevices: DO, watchdog, and a two-channel interrupt/status subdevice. Without IRQ support the third subdevice remains instruction-driven only; with IRQ support it gains `SDF_CMD_READ`, a private async state object, and becomes `dev->read_subdev`.

Starting an async command builds an enabled-interrupt mask from the channel list, stores it in the per-subdevice private state under a spinlock, marks the command active, and writes the mask to the board interrupt-control register. The IRQ handler checks the board IRQ status bit, reads the latched interrupt-status bits, disables only the triggered sources because they are level-sensitive hardware error indicators, then packs the triggered channel positions into one sample according to the current command chanlist. It writes that sample into the Comedi buffer, marks end-of-acquisition when a `TRIG_COUNT` command has completed, and hands control to `comedi_handle_events()`.

Cancel, detach, and reset paths disable interrupt generation, clear outputs, and reset the watchdog.

## Dependencies
- Comedi PCI and async helper layers.
- Shared ADDI watchdog helper module.
- Linux IRQ and spinlock APIs.

## Integration Points
This driver combines a normal DO subdevice with an async DI-like event subdevice representing board interrupt sources, which is slightly unusual for an output-focused board. It relies on Comedi packed-sample semantics (`SDF_PACKED`) for the async status stream.

## Risks
- The interrupt sources are level-sensitive and intentionally left disabled once triggered; software must explicitly manage rearming via new commands or hardware condition changes.
- The async private state is manually allocated and freed outside generic `comedi_alloc_spriv()`/auto-free paths, so detach ordering matters.
- The interrupt subdevice exposes only two logical channels even though it is backed by status/error events, not ordinary digital inputs.

## Test/Build Signals
- Probe success should create three subdevices with the third gaining async capability only when IRQ setup works.
- The command-test contract allows `TRIG_COUNT` or `TRIG_NONE` stop modes, which is a useful runtime validation surface.
- Watchdog helper linkage and proper spinlocked state transitions are critical integration signals.
