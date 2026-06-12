# Research: sources/linux/drivers/comedi/drivers/cb_pcidas64.c

## Purpose
`cb_pcidas64.c` is the primary Comedi low-level driver for a large family of Measurement Computing PCI-DAS 64xx, 60xx, and 4020 boards built around a PLX 9080 bridge. It exposes analog input, analog output, digital I/O, calibration, and EEPROM access, and it handles both simple instruction-based I/O and command-driven streaming with DMA and interrupts.

## Important APIs/data structures
- `struct pcidas64_board`: board capability table describing channel counts, resolutions, ranges, FIFO geometry, layout family, and whether 8255 DIO is present.
- `struct pcidas64_private`: device state for mapped BARs, PLX local addresses, DMA rings and descriptors, cached register images, calibration state, and external clock configuration.
- `setup_subdevices()`: builds up to 10 Comedi subdevices, including AI, AO, DIO, calibration DACs, AD8402 trim pots, and EEPROM.
- AI instruction and command entry points: `ai_rinsn()`, `ai_config_insn()`, `ai_cmdtest()`, `ai_cmd()`, `ai_cancel()`.
- AO entry points: `ao_winsn()`, `ao_cmdtest()`, `ao_cmd()`, `ao_inttrig()`, `ao_cancel()`.
- DMA and interrupt helpers: `alloc_and_init_dma_members()`, `load_first_dma_descriptor()`, `drain_dma_buffers()`, `handle_ai_interrupt()`, `handle_ao_interrupt()`, `handle_interrupt()`.
- Calibration and nonvolatile helpers: `caldac_write()`, `cb_pcidas64_calib_insn_write()`, `cb_pcidas64_ad8402_insn_write()`, `read_eeprom()`, `eeprom_read_insn()`.

## Control flow
- `auto_attach()` selects the board descriptor from PCI ID, enables PCI bus mastering, remaps the PLX, main, and DIO BARs, computes PLX local address decode windows, allocates DMA buffers/descriptors, initializes bridge/STC registers, requests the shared IRQ, and calls `setup_subdevices()`.
- AI single reads in `ai_rinsn()` disable pacing, program either the internal queue or 4020-specific I2C range state, trigger conversion, wait with `comedi_timeout()`, and read from either the pipe register or FIFO.
- AI command execution validates triggers in `ai_cmdtest()`, configures queueing and pacing in `ai_cmd()`, arms DMA unless end-of-scan wakeup forces PIO, enables trigger/gate bits, and optionally starts immediately with `ADC_START_REG`.
- AI interrupts call `handle_ai_interrupt()`, which checks overruns, clears PLX DMA1 interrupt state, drains completed DMA buffers into the Comedi buffer, optionally drains FIFO residue with PIO, and signals end-of-acquisition on scan count or external stop.
- AO streaming uses `ao_cmd()` plus deferred `ao_inttrig()` to preload FIFO, queue chained DMA buffers on channel 0, program DAC trigger/update mode, and start hardware output. `handle_ao_interrupt()` refills DMA buffers and detects underrun/end-of-chain conditions.
- Detach frees IRQ, disables PLX interrupts, unmaps MMIO, disables PCI, and releases DMA allocations.

## Dependencies
- Comedi PCI helpers from `linux/comedi/comedi_pci.h`.
- Generic 8255 support via `linux/comedi/comedi_8255.h` for board families exposing an 8255 PPI.
- PLX 9080 register definitions from local header `plx9080.h`.
- Core Comedi async buffer/event helpers such as `comedi_buf_write_samples()`, `comedi_buf_read_samples()`, `comedi_handle_events()`, `comedi_timeout()`, and trigger validation helpers.
- Linux DMA, IRQ, MMIO, and PCI subsystems.

## Integration points
- Registered as a PCI Comedi driver through `module_comedi_pci_driver(cb_pcidas64_driver, cb_pcidas64_pci_driver)`.
- Integrates with userspace Comedi command infrastructure for buffered AI/AO streaming and calibration utilities through exposed calibration and EEPROM subdevices.
- Uses generic subdevice helpers: `subdev_8255_mm_init()` and `subdev_8255_cb_init()` depending on board layout.
- Exposes internal calibration channels and EEPROM reads as separate subdevices, which higher-level Comedi tools can use for board maintenance and autocalibration.

## Risks
- The driver is highly stateful: cached register images in `pcidas64_private` must stay coherent with hardware, especially across AI/AO overlap and interrupt paths.
- External AI queue and AO command mode conflict on shared hardware FIFO resources; the driver explicitly warns and rejects some combinations.
- 4020 support has many family-specific branches, including I2C-based range setup, 32-bit FIFO semantics, and external master clock handling, which increases regression risk.
- DMA ring management has limited explicit overrun detection; comments acknowledge missing coverage for some ring-buffer failure modes.
- `use_hw_sample_counter()` is compiled to always return false because of a noted race, so hardware capabilities are intentionally left unused.
- EEPROM/I2C bit-banging lacks an explicit mutex and comments note potential concurrency hazards.

## Test/build signals
- Source metadata marks the driver status as `works`.
- The file contains substantial defensive logging around queue misuse, timing, FIFO overrun, invalid calibration channels, and IRQ allocation, which are likely the main runtime diagnostics.
- There are no in-file self-tests; confidence comes from successful PCI probe, IRQ registration, DMA allocation, and command execution through Comedi.
- Build integration signal is strong: the file is a normal kernel module with PCI ID table, `MODULE_DEVICE_TABLE`, and `module_comedi_pci_driver()` registration.
