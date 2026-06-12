# Research: sources/linux/drivers/comedi/drivers/amplc_pc236_common.c

## Purpose
- Implements the shared Comedi helper for Amplicon PC236-family boards.
- Creates the base 8255 digital-I/O subdevice and an optional command-capable pseudo-DI subdevice for interrupt-driven external-trigger wakeups.
- Centralizes interrupt enable/check/cancel behavior while letting board-specific front-ends provide callbacks.

## Important APIs and Data Structures
- `pc236_intr_update()`: toggles the software IRQ-enable latch and invokes an optional board callback.
- `pc236_intr_check()`: confirms that an IRQ is currently enabled and optionally lets the board-specific callback verify/clear the hardware source.
- `pc236_intr_cmdtest()`, `pc236_intr_cmd()`, and `pc236_intr_cancel()`: define the narrow async command API.
- `pc236_interrupt()`: pushes one dummy sample when a valid interrupt occurs.
- `amplc_pc236_common_attach()`: exported helper that allocates the 8255 subdevice and optional IRQ-backed pseudo-input subdevice.

## Control Flow
- Front-end attach code calls `amplc_pc236_common_attach()` with an I/O base and optional IRQ.
- The helper sets `dev->iobase`, allocates two subdevices, and initializes subdevice 0 through `subdev_8255_io_init()`.
- Subdevice 1 starts as unused. If an IRQ can be requested, it becomes a `COMEDI_SUBD_DI` with `SDF_CMD_READ`.
- Async command validation only allows `TRIG_NOW` start, `TRIG_EXT` scan begin, `TRIG_FOLLOW` convert, count-based scan-end, and no stop trigger.
- Starting a command enables IRQ handling; cancel disables it.
- The interrupt handler checks software/hardware eligibility, writes one zero-valued sample to the Comedi buffer, and signals events.

## Dependencies
- Depends on `amplc_pc236.h` for callback hooks and private-state layout.
- Uses the generic Comedi 8255 helper for the real digital-I/O subdevice.
- Uses standard kernel IRQ APIs and Comedi async-buffer helpers.

## Integration Points
- Exported via `EXPORT_SYMBOL_GPL(amplc_pc236_common_attach)` for reuse by multiple PC236-family front-ends.
- Board callbacks allow PCI-family variants to inject variant-specific interrupt acknowledge/enable behavior without duplicating the async command logic.
- The pseudo-DI subdevice behaves more like an event source than a real input port.

## Risks
- The async subdevice always returns zero-valued samples; its purpose is wakeup/event signaling, not actual sampled data.
- If a board-specific callback is missing when hardware acknowledge is required, interrupts could retrigger or be misclassified.
- The narrow command model is easy to misuse if users expect a richer streaming DIO interface.

## Test/Build Signals
- Exports `amplc_pc236_common_attach()` with `EXPORT_SYMBOL_GPL`.
- The file identifies itself as the shared helper for `amplc_pc236` and `amplc_pci236`.
- Successful build requires Comedi 8255 support and generic async/IRQ support.
