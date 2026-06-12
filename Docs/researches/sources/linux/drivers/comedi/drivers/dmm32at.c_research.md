# Research: sources/linux/drivers/comedi/drivers/dmm32at.c

## Purpose
`dmm32at.c` drives the Diamond Systems Diamond-MM-32-AT board. It supports analog input with optional interrupt-driven scan commands, analog output, and a paged 8255 digital I/O subdevice.

## Important APIs/Data Structures
- `dmm32at_airanges`, `dmm32at_aoranges`, and `dmm32at_rangebits[]`: range metadata and board-specific programming values.
- `dmm32at_ai_set_chanspec()`: programs scan length, range, polarity, and channel bounds.
- `dmm32at_ai_cmdtest()` / `dmm32at_ai_cmd()` / `dmm32at_ai_cancel()`: asynchronous AI scan support.
- `dmm32at_setaitimer()`: programs the board’s paged 8254-style timer registers.
- `dmm32at_isr()`: interrupt path that drains one full scan per interrupt.
- `dmm32at_8255_io()`: callback used by the helper 8255 subdevice to switch register pages safely.

## Control Flow
- Attach only accepts specific fixed base addresses, resets/detects the board, optionally requests an IRQ, and then allocates AI, AO, and 8255-backed DIO subdevices.
- Instruction AI configures channel/range state, starts a conversion, polls board status, and reads a 16-bit sample.
- Command validation requires timer-driven scans and conversions, rounds conversion timing to one of four discrete settling periods, and requires consecutive same-gain chanlists.
- Command execution programs the scan, clears pending interrupt state, waits for readback settle, then either starts periodic scanning via the timer or triggers a single interrupt-driven scan.
- The interrupt handler reads one sample per channel in the chanlist, updates Comedi buffers/events, and resets the interrupt latch.

## Dependencies
- Comedi core plus `comedi_8255.h`.
- Linux interrupt and delay support.
- Page-switched board register model controlled through `DMM32AT_CTRL_REG`.

## Integration Points
- The 8255 subdevice is exposed through `subdev_8255_cb_init()` with a board-specific paged I/O callback.
- Async AI support exists only when an IRQ is configured.
- Timer programming and 8255 access both depend on correct page switching, so the driver serializes those register accesses with `dev->spinlock`.

## Risks
- The driver only accepts a small set of base addresses; any undocumented addressing mode would be rejected.
- Paged register access is inherently race-prone; incorrect locking would cross-wire timer, status, and 8255 accesses.
- Conversion timing is quantized into a few allowed values rather than continuously rounded from the requested `convert_arg`.

## Test/Build Signals
- Module description explicitly identifies the Diamond-MM-32-AT.
- The file contains a board-detection reset sequence and explicit unsupported-base rejection, which are good attach-time validation signals.
- Async AI, AO readback, and helper-8255 integration all indicate a relatively complete board model.

