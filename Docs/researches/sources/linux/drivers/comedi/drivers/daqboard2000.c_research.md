# Research: sources/linux/drivers/comedi/drivers/daqboard2000.c

## Purpose
`daqboard2000.c` drives IOtech DAQBoard/2000-family PCI devices. It supports analog input, analog output, and 8255-backed digital I/O, and it contains a required FPGA/CPLD firmware-loading path before normal board operation can begin.

## Important APIs/data structures
- `struct db2k_boardtype`: distinguishes supported board variants, mainly by AO channel count.
- `struct db2k_private`: currently stores the remapped PLX register block.
- AI helpers: `db2k_write_acq_scan_list_entry()`, `db2k_setup_sampling()`, `db2k_ai_status()`, `db2k_ai_insn_read()`.
- AO helpers: `db2k_ao_eoc()` and `db2k_ao_insn_write()`.
- Firmware/programming path: `db2k_reset_local_bus()`, `db2k_reload_plx()`, `db2k_pulse_prog_pin()`, `db2k_wait_cpld_init()`, `db2k_wait_cpld_txready()`, `db2k_write_cpld()`, `db2k_wait_fpga_programmed()`, `db2k_load_firmware()`.
- Initialization path: `db2k_initialize_adc()`, `db2k_activate_reference_dacs()`, `db2k_auto_attach()`, `db2k_detach()`.
- 8255 callback bridge: `db2k_8255_cb()`.

## Control flow
- `db2k_auto_attach()` validates the board ID from PCI match data, enables the PCI device, remaps PLX BAR0 and board MMIO BAR2, allocates three subdevices, loads firmware through `comedi_load_firmware()`, initializes ADC/DAC state, then creates AI, AO, and callback-backed 8255 DIO subdevices.
- Firmware loading searches for a start sequence in the blob, strips a header, checks PLX EEPROM presence, then up to three times resets the local bus, reloads PLX state, pulses the program pin, waits for CPLD init, streams 16-bit words into the CPLD/FPGA path, waits for DONE, and resets/reloads PLX again.
- AI immediate reads reset acquisition FIFOs/pipes, set a long pacer period to avoid accidental multiple samples, program a four-word scan-list entry for the requested channel/gain, start scan-list execution, enable the pacer, wait for hardware status transitions, read the result FIFO, and stop pacer/scan-list logic.
- AO writes place each sample into the selected DAC setting register, wait for the corresponding busy bit to clear via `comedi_timeout()`, and update readback.
- The detach path only unmaps the PLX window explicitly and otherwise delegates PCI cleanup to `comedi_pci_detach()`.

## Dependencies
- Comedi PCI support and generic 8255 callback initialization.
- PLX 9080 definitions from `plx9080.h`.
- External firmware file `daqboard2000_firmware.bin`, declared with `MODULE_FIRMWARE`.
- Linux delay, MMIO, PCI, and timeout infrastructure.

## Integration points
- Registers as a PCI Comedi driver with subsystem-device matching for DAQBoard/2000 and /2001.
- Uses `comedi_load_firmware()` during attach, making firmware availability a hard prerequisite for successful probe.
- Exposes digital I/O through `subdev_8255_cb_init()` with a callback that maps 8255 port numbers onto 16-bit MMIO registers.

## Risks
- The driver is partially reverse-engineered from Windows code and comments explicitly note incomplete understanding of the hardware.
- Several functions are stubs (`db2k_adc_stop_dma_transfer()`, `db2k_initialize_ctrs()`, `db2k_initialize_tmrs()`, `db2k_dac_disarm()`), which means unsupported or unfinished areas remain in-tree.
- AI sampling setup includes comments calling the chosen insn path conservative and potentially inefficient.
- Firmware parsing and CPLD programming are fragile paths with multiple timeout and revision branches; bad firmware content or unexpected board revisions will fail probe.

## Test/build signals
- Source metadata marks status as `works`, but the comments describe significant reverse-engineering debt.
- Successful build and runtime probe depend on the external firmware blob being available.
- Attach-time firmware programming, reference-DAC activation, and simple AI/AO insn paths are the strongest observable runtime signals because there are no in-file tests.
