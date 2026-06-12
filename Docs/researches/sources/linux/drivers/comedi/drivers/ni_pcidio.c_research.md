# Research: sources/linux/drivers/comedi/drivers/ni_pcidio.c

## Purpose

`ni_pcidio.c` implements the Comedi driver for National Instruments high-speed digital I/O boards: PCI-DIO-32HS, PXI-6533, and PCI-6534. Unlike the MIO drivers, it is self-contained and focuses on a single 32-channel packed DIO subdevice with async input support, optional DMA through MITE, and mandatory FPGA firmware loading for PCI-6534.

## Important APIs and data structures

- The file defines the board register map locally through a dense set of `#define` and `enum` constants for FIFO, protocol, interrupt, DMA, and firmware registers.
- `struct nidio_board` captures board identity, firmware requirement, and timing capability; `nidio_boards[]` is the board table used during PCI attach.
- `struct nidio96_private` owns the MITE handle, DIO state, cached `OP_MODEBits`, one DMA channel/ring for digital input, and a spinlock protecting DMA-channel ownership.
- `ni_pcidio_cmdtest()`, `ni_pcidio_cmd()`, `ni_pcidio_inttrig()`, `ni_pcidio_cancel()`, and `ni_pcidio_poll()` form the async command interface for timed or externally triggered digital acquisition.
- `nidio_interrupt()` is the runtime IRQ handler. It drains FIFO data when not using DMA-assisted buffering, acknowledges transfer-complete and error conditions, and raises Comedi async events.
- Firmware support is handled by `pci_6534_load_fpga()`, `pci_6534_reset_fpgas()`, and `pci_6534_upload_firmware()`, which sequence three images into the PCI-6534 FPGA complex using `comedi_load_firmware()`.

## Control flow

PCI probe enters through `ni_pcidio_pci_probe()` and `comedi_pci_auto_config()`, then `nidio_auto_attach()` performs all construction. It enables the PCI device, allocates `nidio96_private`, attaches the MITE bridge, allocates the DI DMA ring, optionally uploads firmware for PCI-6534, resets the board, allocates one subdevice, and wires its instruction and command callbacks. If the PCI function exposes an IRQ, the driver registers `nidio_interrupt()`.

Runtime synchronous DIO uses `ni_pcidio_insn_config()` to set pin direction bits and `ni_pcidio_insn_bits()` to read or write the 32-bit port image. Async acquisition starts with `ni_pcidio_cmdtest()` validating trigger combinations, then `ni_pcidio_cmd()` programs protocol registers, timing, transfer count, DMA routing, and interrupt enables. If `TRIG_INT` is requested, `ni_pcidio_inttrig()` performs the deferred start. Interrupts and `ni_pcidio_poll()` move captured data into the Comedi buffer. Shutdown uses `ni_pcidio_cancel()` to disable interrupts and release the MITE channel; module detach frees IRQ, DMA ring, MITE attachment, MMIO mapping, and PCI enablement.

## Dependencies

- Linux PCI, interrupt, delay, and scheduler facilities.
- Comedi PCI glue for probe/auto-config, subdevice allocation, async buffering, DIO helpers, and firmware loading.
- `mite.h` for DMA ring allocation, DMA channel reservation, DMA synchronization, and MITE bridge attachment.
- The driver uses module firmware declarations for `ni6534a.bin`, `niscrb01.bin`, and `niscrb02.bin`, so correct runtime operation of PCI-6534 depends on external firmware availability.

## Integration points

- The driver publishes a single Comedi subdevice with both instruction-based DIO and command-based acquisition semantics.
- MITE DMA is integrated only for digital input capture on group 1; the file does not expose a broader shared DMA framework.
- The PCI device table binds three NI PCI IDs to `nidio_boards[]`, and `module_comedi_pci_driver()` exposes the module to the kernel PCI layer.
- Firmware upload is integrated directly into attach, making board usability contingent on a successful load before subdevice creation completes.

## Risks

- The driver’s async path is input-centric and register-scripted; incorrect protocol programming can break capture timing in ways that are difficult to diagnose from user space.
- Interrupt handling includes explicit “too much work” escape hatches that disable master interrupts if the loop spins too long, which is defensive but can terminate acquisition abruptly.
- DMA ownership is guarded by a separate spinlock, and correctness depends on coordination between interrupt context, polling, and cancel paths.
- PCI-6534 is uniquely risky because attach can fail on firmware reset/load sequencing, timeout polling, or missing firmware blobs.
- Comments explicitly state that only simple digital I/O is supported and that handshaking is not implemented, so users may over-assume hardware capability based on the board family rather than the driver.

## Test/build signals

- The module is self-contained and registers through `module_comedi_pci_driver(ni_pcidio_driver, ni_pcidio_pci_driver)`.
- `#define USE_DMA` materially changes interrupt enable masks and the data movement model, so build-time configuration affects runtime behavior.
- The file advertises three firmware blobs with `MODULE_FIRMWARE(...)`, which is a strong runtime dependency signal and a likely source of attach failures in testing.
- The top-of-file status comment says `works`, but it also documents scope limits: DMA mostly works only for timed input mode, and firmware is required after power-up for PCI-6534.
