# Research: sources/linux/drivers/comedi/drivers/ni_labpc_common.c

## Purpose
This file is the behavioral core for the Lab-PC driver family. It implements AI/AO/DIO subdevice behavior, command validation/execution, interrupt handling, EEPROM and calibration DAC access, and the common attach/detach logic shared by ISA, PCI, and PCMCIA front-ends.

## Important APIs/data structures
- `enum scan_mode` captures the supported chanlist shapes: single channel, repeated single channel with interval pacing, multichannel ascending, and multichannel descending.
- `labpc_ai_set_chan_and_gain()`, `labpc_setup_cmd6_reg()`, and the timing helpers derive register values from chanlists, ranges, references, and transfer mode.
- `labpc_ai_cmdtest()` and `labpc_ai_cmd()` are the main async AI interfaces.
- `labpc_interrupt()` handles FIFO, half-full, DMA-terminal-count, and error conditions.
- `labpc_ao_insn_write()`, `labpc_calib_insn_write()`, and `labpc_eeprom_insn_write()` expose AO, caldac, and EEPROM programming interfaces.
- `labpc_common_attach()` constructs the five-subdevice device model used by all Lab-PC transports.

## Control flow
- `labpc_common_attach()` allocates `labpc_private`, chooses byte accessors based on whether `dev->mmio` is present, initializes command registers, optionally requests an IRQ, allocates pacer/counter 8254 instances, allocates five subdevices, and populates AI, AO, 8255 DIO, calibration, and EEPROM roles depending on board capabilities.
- Immediate AI reads cancel any running command path, program channel/range/reference state, initialize counters, clear the FIFO, start a conversion, poll for end of conversion, and read samples from the 16-bit FIFO interface.
- Async AI command setup validates trigger combinations and chanlist shape, chooses a transfer strategy (`isa_dma_transfer`, `fifo_half_full_transfer`, or `fifo_not_empty_transfer`), programs counters and trigger registers, optionally prepares ISA DMA, and arms interrupts.
- `labpc_interrupt()` reads cached status bytes, rejects spurious interrupts, handles overrun/overflow errors, drains DMA or FIFO data, detects external stop-trigger completion, and posts Comedi events.
- Calibration and EEPROM logic use a shared serial-bit-bang path via `CMD5`/`STAT2` to write caldacs and read/write EEPROM bytes.

## Dependencies
- Depends on `ni_labpc.h`, `ni_labpc_regs.h`, and optional DMA hooks from `ni_labpc_isadma.h`.
- Uses generic Comedi 8254 and 8255 helpers heavily.
- Uses Linux MMIO and port-I/O accessors indirectly through function pointers stored in `labpc_private`.

## Integration points
- Called by `ni_labpc.c`, `ni_labpc_cs.c`, and `ni_labpc_pci.c` after those files establish transport-specific resources and `board_ptr`.
- Expects optional ISA-DMA helpers to mutate shared `labpc_private` state during acquisition when DMA mode is selected.
- Exports `labpc_common_attach()` and `labpc_common_detach()` for the transport wrappers.

## Risks
- The command/interrupt path has several hardware-specific branches for scan direction, external triggers, and transfer mode; regressions are likely if any register-bit assumptions change.
- `labpc_common_detach()` only frees `devpriv->counter` explicitly; resource ownership for `dev->pacer` and other allocations depends on broader Comedi conventions.
- EEPROM and caldac writes are serialized through manual bit-banging with microsecond delays, so timing-sensitive hardware or scheduler effects could matter.
- The Lab-PC+ chanlist rules are intentionally strict and non-obvious, which can look like user error when they are actually hardware constraints.

## Test/build signals
- Build signal: exported helper module used by multiple transport-specific drivers.
- Runtime signal: attach shape changes with board capabilities, especially `has_ao` and `is_labpc1200`.
- No automated tests exist; practical checks are correct subdevice construction, stable async AI behavior under different transfer modes, and readable/writable calibration and EEPROM subdevices on 1200-class boards.
