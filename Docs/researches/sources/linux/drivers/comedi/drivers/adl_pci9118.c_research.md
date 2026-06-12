# Research: sources/linux/drivers/comedi/drivers/adl_pci9118.c

## Purpose
- Implements the Comedi driver for ADLink PCI-9118DG/HG/HR multifunction boards.
- Provides AI, AO, DI, and DO subdevices, with both instruction-based and command-based AI paths.
- Supports several acquisition modes, including DMA, interrupt-driven transfer, external start/stop, and optional software sample-and-hold timing.

## Important APIs and Data Structures
- `struct pci9118_boardinfo`: captures board identity and whether AI is 12-bit/16-bit or HG-range capable.
- `struct pci9118_dmabuf`: describes one DMA buffer and its current effective transfer size.
- `struct pci9118_private`: central state for DMA mode, trigger mode, sample padding, start/stop external trigger handling, and S&H configuration.
- `pci9118_ai_cmdtest()` and `pci9118_ai_cmd()`: validate and realize the complex trigger matrix.
- `pci9118_ai_setup_dma()`, `pci9118_ai_get_dma()`, and `pci9118_ai_dma_xfer()`: implement aligned DMA acquisition and scan trimming.
- `pci9118_interrupt()`: arbitrates AMCC DMA interrupts, AI status faults, and external-trigger state transitions.
- `pci9118_set_chanlist()`: programs the board scan queue, including inserted front/back padding samples.

## Control Flow
- Manual attach can search the PCI bus by bus/slot with `pci9118_find_pci()`; auto-attach trusts the PCI ID context.
- `pci9118_common_attach()` enables the PCI device, sets bus mastering, allocates the 8254 pacer, requests the IRQ, allocates DMA buffers, applies mux/S&H options, and creates 4 subdevices.
- Synchronous AI reads use a one-entry chanlist, disable burst/trigger features, reset FIFO, start software conversions, and poll `PCI9118_AI_STATUS_ADRDY`.
- Command validation in `pci9118_ai_cmdtest()` allows several trigger combinations but rejects incompatible scan/convert/start/stop arrangements and mixed differential/single-ended or bipolar/unipolar chanlists.
- `pci9118_ai_cmd()` chooses an acquisition mode, computes extra pre/post samples for DMA alignment or software S&H, programs timers and chanlist memory, then arms DMA or interrupt transfer.
- `pci9118_interrupt()` first acknowledges AMCC interrupt state, rejects DMA aborts or AI overflow conditions, then either consumes DMA buffers or individual samples and marks end-of-acquisition events.
- `pci9118_ai_cancel()` unwinds DMA, pacer, scan queue, interrupt enables, and command state.

## Dependencies
- PCI attachment and IRQ handling via `comedi_pci.h`.
- Timer math and pacer control via `comedi_8254.h`.
- AMCC S5933 register and interrupt definitions from `amcc_s5933.h`.
- DMA allocation through `dma_alloc_coherent()` and bus-master enable via `pci_set_master()`.

## Integration Points
- BAR0 is used for the AMCC S5933 controller and BAR2 for the board register set.
- The analog-input subdevice is the read subdevice when IRQ setup succeeds.
- The driver exposes manual-attach-only behavior that auto-attach cannot express, including external mux sizing and software S&H delays.
- DMA transfers are shaped to match Comedi async buffer sizing and `CMDF_WAKE_EOS` behavior.

## Risks
- The file documents a core probe limitation: all supported boards share the same PCI vendor/device IDs, so auto-attach defaults to the first board type unless manually corrected.
- DMA requires 32-bit alignment; odd scan lengths and `CMDF_WAKE_EOS` trigger multiple fallback cases and can disable DMA entirely.
- Mixed differential/single-ended and mixed bipolar/unipolar chanlists are rejected.
- External start and stop trigger sequencing is stateful and depends on correct interrupt delivery.
- Multiple fatal AI conditions are detected in the interrupt path: FIFO full, burst overrun, overrun, and AMCC DMA aborts.

## Test/Build Signals
- Built as a PCI Comedi driver through `module_comedi_pci_driver(adl_pci9118_driver, adl_pci9118_pci_driver)`.
- The file labels the driver `Status: works` but keeps large FIXME blocks and a detailed hardware-limitations section.
- Correct build and behavior depend on AMCC S5933 definitions, PCI bus-master support, and Comedi 8254 support.
