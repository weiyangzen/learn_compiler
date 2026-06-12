# Research: sources/linux/drivers/comedi/drivers/cb_pcimdas.c

## Purpose
`cb_pcimdas.c` supports the PCIM-DAS1602/16 and PCIe-DAS1602/16 boards. It provides simple analog input, analog output, discrete digital I/O, an 8255 block, and an exposed 8254 counter subdevice, but it intentionally stops short of using interrupts or FIFO-based analog input streaming.

## Important APIs/data structures
- `struct cb_pcimdas_private`: stores the DAQ I/O base and the auxiliary BADR3 register base.
- AI helpers: `cb_pcimdas_ai_eoc()` and `cb_pcimdas_ai_insn_read()`.
- AO helper: `cb_pcimdas_ao_insn_write()`.
- Discrete DIO helpers: `cb_pcimdas_di_insn_bits()` and `cb_pcimdas_do_insn_bits()`.
- Counter control hook: `cb_pcimdas_counter_insn_config()`.
- Board-configuration readers: `cb_pcimdas_pacer_clk()`, `cb_pcimdas_is_ai_se()`, `cb_pcimdas_is_ai_uni()`.
- Attach path: `cb_pcimdas_auto_attach()`.

## Control flow
- `cb_pcimdas_auto_attach()` enables the PCI function, stores BAR2/BAR3/BAR4 addresses, allocates a generic 8254 device with `comedi_8254_io_alloc()`, then allocates six subdevices: AI, AO, 8255 DIO, main-connector DI, main-connector DO, and an exposed 8254 counter subdevice.
- AI reads are immediate-mode only. `cb_pcimdas_ai_insn_read()` forces software-paced mode, disables burst scanning, writes gain and mux registers for a single-channel scan, triggers each conversion with a soft-trigger register write, waits for end-of-conversion via `comedi_timeout()`, and reads the result word.
- AO writes simply write each sample to the per-channel AO register and update Comedi readback storage.
- Counter configuration only handles clock-source selection/query for the user counter path; it programs a control bit that selects internal 100 kHz or external pin-21 clock.
- The attach path marks pacer counters 1 and 2 busy because they are reserved internally.

## Dependencies
- Comedi PCI support and generic `subdev_8255_io_init()`.
- Generic 8254 support via `linux/comedi/comedi_8254.h` and `comedi_8254_io_alloc()`.
- PLX 9052 register definitions from `plx9052.h`.
- Standard Comedi timeout and readback helpers.

## Integration points
- Registers as a PCI Comedi driver with two PCI IDs, one for legacy PCI and one for PCIe.
- Exposes the 8254 through `comedi_8254_subdevice_init()` and extends it by installing `cb_pcimdas_counter_insn_config` into `dev->pacer->insn_config`.
- Reads physical board jumper/switch state at runtime from status bits, so the reported AI channel count and range table depend on hardware configuration rather than static model data alone.

## Risks
- The source header labels the driver `experimental`, which is the clearest maintenance signal.
- AI support is deliberately limited to single-channel software-triggered reads; multi-channel, interrupt-driven, and FIFO paths are absent even though the hardware appears capable.
- AO range is jumper-selected and not software-readable, so the exported range table represents possible settings rather than the verified active setting.
- Counter subdevice availability is partially constrained because two counters are flagged busy for pacer use.

## Test/build signals
- Build path is conventional: PCI probe plus `module_comedi_pci_driver()`.
- Runtime validation hinges on simple insn operations, status-bit reads, and generic 8254/8255 integration rather than bespoke self-tests.
- The file comments include manual references and explicitly call out unsupported features, which is a useful boundary signal for reviewers and test authors.
