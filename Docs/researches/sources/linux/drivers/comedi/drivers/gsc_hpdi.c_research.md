# Research: sources/linux/drivers/comedi/drivers/gsc_hpdi.c

## Purpose
This file implements the Comedi PCI driver for General Standards high-speed parallel digital interface boards. The implemented data path is receive-oriented digital streaming using PLX9080 DMA and a single 32-bit digital subdevice.

## Important APIs/data structures
- `struct hpdi_private` owns PLX MMIO, coherent DMA buffers, DMA descriptors, FIFO sizing, and transfer accounting.
- `gsc_hpdi_setup_dma_descriptors()` builds a cyclic descriptor chain over four DMA buffers.
- `gsc_hpdi_cmd_test()`, `gsc_hpdi_cmd()`, and `gsc_hpdi_cancel()` implement Comedi command-mode digital acquisition.
- `gsc_hpdi_interrupt()` services PLX and board interrupts and advances the Comedi async buffer through `gsc_hpdi_drain_dma()`.
- `gsc_hpdi_init_plx9080()` and `gsc_hpdi_init()` program the bridge and board before use.

## Control flow
`gsc_hpdi_auto_attach()` enables the PCI device, sets bus mastering, remaps the PLX bridge and board MMIO bars, initializes the PLX DMA mode, requests a shared IRQ, allocates coherent DMA buffers and descriptor memory, seeds a default block size, allocates one `DIO` subdevice, and finishes with board initialization.

At runtime, the only command path is streaming digital input. `gsc_hpdi_cmd_test()` validates a strict trigger model: `TRIG_NOW` start, external scan pacing, and ordered 32-channel chanlists. `gsc_hpdi_cmd()` resets the RX FIFO, aborts old DMA, points PLX DMA channel 0 at the cyclic descriptor list, enables board interrupts, and turns on RX. Interrupts acknowledge PLX DMA events, drain any completed DMA blocks into the Comedi buffer, detect RX overrun/underrun, and signal `COMEDI_CB_EOA` when finite acquisition counts expire.

## Dependencies
- Linux PCI, interrupt, delay, spinlock, and coherent DMA APIs.
- Comedi PCI async buffer/event APIs.
- `plx9080.h` register definitions for DMA engine control.

## Integration points
- Registered through `module_comedi_pci_driver()`.
- Exposes one `COMEDI_SUBD_DIO` subdevice with `SDF_LSAMPL` and `SDF_CMD_READ`.
- Allows `INSN_CONFIG_BLOCK_SIZE` to retune DMA block granularity from user space.

## Risks
- File header says only receive mode works and transmit is not supported.
- The command path rejects configurations where `s->io_bits` is non-zero, so it behaves as an input streamer despite the `DIO` type.
- `gsc_hpdi_drain_dma()` contains an explicit `XXX` about missing overrun detection.
- The driver relies on complex PLX/board interrupt coordination and cyclic DMA descriptor correctness, which raises maintenance risk.
- Only one specific PLX subsystem ID is matched, and manual configuration is unsupported.

## Test/build signals
- Header marks the driver as partially working and updated through 2012.
- The file contains explicit attach-time checks for descriptor alignment, DMA allocation, and IRQ availability.
- No in-file tests exist; robustness is inferred from runtime warnings/errors and the command-mode validation logic.
