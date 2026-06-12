# Research: sources/linux/drivers/comedi/drivers/das16.c

## Purpose
`das16.c` is a large ISA-family Comedi driver for many DAS16-compatible boards. It supports polled analog input, optional DMA-backed streaming commands, optional analog output, built-in digital I/O, optional 8255 DIO expansion, and 8254 pacing.

## Important APIs/Data Structures
- `struct das16_board`: per-model capabilities such as AI resolution, max speed, optional AO, optional 8255, ID nibble, and I/O footprint.
- `struct das16_private_struct`: runtime state for DMA, extra I/O region, timer, control register mirror, burst capability, and related streaming state.
- `das16_cmd_test()` / `das16_cmd_exec()` / `das16_cancel()`: asynchronous AI command pipeline.
- `das16_ai_setup_dma()` and `das16_interrupt()`: DMA-buffer management and sample harvesting.
- `das16_ai_munge()`: converts little-endian/DMA sample layout into Comedi samples.
- `das16_attach()` / `das16_detach()`: resource allocation, board probing, subdevice setup, and teardown.

## Control Flow
- Attach validates optional clock selection, allocates private state, reserves one or two I/O regions depending on board size, probes board ID bits, allocates a pacer, optionally allocates ISA DMA, then constructs AI, AO, DI, DO, and optional 8255 subdevices.
- Instruction AI reads program mux/range, trigger a conversion through `DAS16_TRIG_REG`, poll `das16_ai_eoc()`, and extract the sample.
- Command validation enforces a narrow trigger matrix and requires consecutive channels with identical gain.
- Command execution sets up mux/range for the scan, configures the pacer, arms DMA, starts a software watchdog timer, and enables DMA/pacer bits in the control register.
- Cancellation disables interrupts, DMA, pacing, and burst state.
- Detach resets hardware, frees DMA, releases any extra region, and falls back to legacy detach cleanup.

## Dependencies
- Comedi core plus helper libraries `comedi_8254.h`, `comedi_8255.h`, and `comedi_isadma.h`.
- Linux timer, interrupt, and ISA I/O primitives.
- Board-specific analog range tables and gain lookup tables defined in this file.

## Integration Points
- The driver exposes a variable subdevice topology: AI is always present, AO and 8255 vary by board model.
- Streaming AI support only appears when ISA DMA was successfully allocated.
- Boards with extended `0x400` register windows use a second region and enable burst-capable behavior through the DAS1600 registers.

## Risks
- The DMA path explicitly rejects `CMDF_PRIORITY`; the file documents that ISA DMA is unsafe in that mode.
- Some boards lose the 8255 if placed on an odd 16-byte boundary; the driver detects this and disables that subdevice, which is a compatibility edge case.
- Behavior differs materially between classic DAS16 and DAS1600-style boards, including clock source detection and burst support.
- Board identification relies on limited probe bits, so close variants with similar IDs could be fragile if metadata is wrong.

## Test/Build Signals
- Module description says “Comedi driver for DAS16 compatible boards”.
- The file contains extensive board tables and explicit attach-time probing, indicating it is meant to cover many legacy variants from one binary.
- Presence of full `do_cmdtest`/`do_cmd`/`cancel`/`munge` plumbing is a strong signal that asynchronous AI paths are intended to be production-capable when DMA is available.

