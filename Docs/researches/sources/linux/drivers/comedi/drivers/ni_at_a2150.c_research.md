# Research: sources/linux/drivers/comedi/drivers/ni_at_a2150.c

## Purpose
This file drives legacy ISA AT-A2150 boards as Comedi analog-input devices. It supports single-shot reads and DMA-backed asynchronous scans, including external start triggering, channel grouping constraints, and board-specific master clock selection.

## Important APIs/data structures
- `struct a2150_board` describes each board’s available master clocks and minimum AI period.
- `struct a2150_private` tracks ISA DMA state, remaining sample count, IRQ/DMA register bits, and cached configuration bits.
- `a2150_get_timing()` chooses the nearest supported period and encodes clock/divider bits into `config_bits`.
- `a2150_set_chanlist()` encodes only legal 1-, 2-, or 4-channel hardware groupings.
- `a2150_ai_cmdtest()` and `a2150_ai_cmd()` define the buffered acquisition interface.
- `a2150_interrupt()` drains DMA buffers into Comedi’s async buffer and manages reprogramming or end-of-acquisition events.

## Control flow
- `a2150_attach()` allocates private state, reserves the ISA I/O region, probes the board from status ID bits, optionally allocates IRQ+DMA for async commands, allocates the pacer and the sole AI subdevice, programs IRQ/DMA levels, resets calibration/power bits, waits for offset calibration to finish, and enables analog inputs.
- Single-sample reads use `a2150_ai_rinsn()`: reset FIFO, force a 1-channel chanlist, disable DMA, start a software-triggered acquisition, discard the initial antialias-filter latency samples, then return converted data after XORing to unsigned coding.
- Command setup validates trigger sources, constrains chanlists, converts requested scan timing to supported timing, sizes and programs the ISA DMA buffer, enables board DMA/interrupts, chooses delayed or immediate triggering, and starts acquisition.
- The IRQ handler assumes DMA terminal-count interrupts, disables the active DMA transfer, computes residue/leftover counts, copies samples into the Comedi buffer, optionally re-arms DMA, clears the interrupt, and signals events.

## Dependencies
- Depends on Comedi ISA DMA support via `comedi_isadma.h` and pacer programming via `comedi_8254.h`.
- Uses Linux ISA I/O, delays, and interrupt services directly.
- Uses generic Comedi timeout and async-buffer helpers.

## Integration points
- Registers as a legacy attach-style Comedi ISA driver rather than PCI/PCMCIA auto-attach.
- Async command support exists only when both IRQ and DMA allocation succeed; otherwise the AI subdevice remains instruction-read only.
- Board differences are confined to the timing table and probe ID handling.

## Risks
- The driver requires a very specific channel grouping model, and `a2150_ai_cmd()` reads `cmd->chanlist[2]` when configuring coupling, which is sensitive when `chanlist_len < 3`.
- The interrupt path treats missing `DMA_TC_BIT` as an error and abort signal, so any alternate interrupt cause looks like a failure.
- Real-time mode (`CMDF_PRIORITY`) is explicitly rejected because DMA handling is not compatible.

## Test/build signals
- Build signal: standalone legacy Comedi module with no PCI/PCMCIA registration.
- Runtime signal: attach waits for hardware offset calibration and fails with `-ETIME` if that never completes.
- No automated tests are present; the key operational checks are valid board ID probing, successful IRQ/DMA allocation for async mode, and correct timing rounding through `a2150_get_timing()`.
