# Research: sources/linux/drivers/comedi/drivers/cb_pcidda.c

## Purpose
`cb_pcidda.c` drives Measurement Computing PCI-DDA analog output boards. It focuses on immediate analog output writes, restores calibration from onboard EEPROM, and exposes two 8255 digital I/O blocks alongside the DAC channels.

## Important APIs/data structures
- `struct cb_pcidda_board`: per-model AO channel count and bit width.
- `struct cb_pcidda_private`: stores the DAQ register base, cached serial-control bits, current per-channel output range, and a software copy of 128 EEPROM words.
- Serial helpers: `cb_pcidda_serial_in()`, `cb_pcidda_serial_out()`, `cb_pcidda_read_eeprom()`.
- Calibration helpers: `cb_pcidda_write_caldac()` and `cb_pcidda_calibrate()`.
- Main output path: `cb_pcidda_ao_insn_write()`.
- Attach path: `cb_pcidda_auto_attach()`.

## Control flow
- `cb_pcidda_auto_attach()` selects the board by PCI ID, enables PCI resources, maps BAR2/BAR3 bases, allocates three subdevices, initializes the AO subdevice plus two 8255 DIO subdevices, reads the full calibration EEPROM, and programs initial calibration DAC values for each AO channel.
- `cb_pcidda_ao_insn_write()` checks whether the requested range differs from the cached channel range. If so, it recalibrates the channel from EEPROM-derived gain/offset values, then programs the DA control register and writes each sample to the selected DAC register.
- EEPROM access is fully software-driven: `cb_pcidda_read_eeprom()` builds an instruction/address bitstream, routes the serial path to the EEPROM, clocks data out, and stores a 16-bit word.
- Calibration writes route serialized values to the proper caldac and logical subchannel based on AO channel and range.

## Dependencies
- Comedi PCI attachment helpers from `linux/comedi/comedi_pci.h`.
- Generic 8255 subdevice support from `linux/comedi/comedi_8255.h`.
- Standard PIO helpers `inw_p()` and `outw_p()` for serialized calibration and EEPROM transactions.

## Integration points
- Registers as a Comedi PCI driver with a PCI ID table covering 2-, 4-, and 8-channel variants in 12-bit and 16-bit forms.
- Uses `subdev_8255_io_init()` twice to expose both onboard 8255 devices rather than implementing bespoke DIO logic.
- Presents calibration behavior implicitly through normal AO writes; there is no separate calibration subdevice.

## Risks
- Only simple AO writes are supported; no command-based buffered output exists.
- Calibration depends on EEPROM content layout assumptions (`0x7 + index`, `0x8 + index`). If board revisions differ, outputs will be miscalibrated.
- The serialized EEPROM/caldac protocol is timing-sensitive and implemented with raw programmed I/O, so hardware quirks may be hard to diagnose.
- `ao_range[]` starts from zeroed memory, so channel calibration defaults to range 0 until a channel is first written in another range.

## Test/build signals
- Source header marks the driver status as `works`.
- Module wiring is standard and low-risk: PCI probe, auto-configure, and `module_comedi_pci_driver()` registration are present.
- Runtime evidence is mostly from successful EEPROM reads and lack of write-path errors; the file contains no dedicated test hooks.
- The driver is narrow in scope, which reduces control-flow complexity compared with the streaming drivers in this directory.
