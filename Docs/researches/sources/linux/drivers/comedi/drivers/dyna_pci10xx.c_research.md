# Research: sources/linux/drivers/comedi/drivers/dyna_pci10xx.c

## Purpose
This file implements a Comedi PCI driver for Dynalog India PCI-1050 DAQ hardware. It supports immediate analog input, a single analog output, 16-bit digital input, and 16-bit digital output.

## Important APIs/data structures
- `struct dyna_pci10xx_private` contains a mutex and the secondary I/O base (`BADR3`) used for digital I/O.
- `dyna_pci10xx_ai_eoc()` polls the board status by reading `dev->iobase` and checking bit 15.
- `dyna_pci10xx_insn_read_ai()` performs software-triggered conversions with a timeout loop.
- `dyna_pci10xx_insn_write_ao()`, `dyna_pci10xx_di_insn_bits()`, and `dyna_pci10xx_do_insn_bits()` implement immediate outputs and bitwise DIO access.
- `range_codes_pci1050_ai[]` maps Comedi ranges to board-specific programming bits.

## Control flow
`dyna_pci10xx_auto_attach()` enables the PCI device, captures BAR2 as the main I/O base and BAR3 as the digital I/O base, initializes a mutex, and allocates four subdevices.

Analog reads lock the mutex, write channel/range bits to `dev->iobase + 2` to start conversion, wait briefly, poll `dyna_pci10xx_ai_eoc()` via `comedi_timeout()`, and then read the 12-bit result from the base register. Analog output simply writes each provided sample to the base register. Digital reads and writes go through `BADR3`, with `comedi_dio_update_state()` used to track software-visible output state.

## Dependencies
- Linux delay and mutex primitives.
- Comedi PCI helpers for attach/detach.
- Legacy port-I/O accessors (`inw_p()`, `outw_p()`).

## Integration points
- Registered via `module_comedi_pci_driver()`.
- Hooks into Comedi as separate `AI`, `AO`, `DI`, and `DO` subdevices.
- Uses the PLX vendor ID in the PCI table because the board vendor reused the bridge vendor ID.

## Risks
- Device matching is broad: the PCI table keys only on `PCI_VENDOR_ID_PLX` and device `0x1050`, so misidentification risk depends on deployment environment.
- There is no interrupt or DMA path; all operations are immediate and mutex-serialized.
- AO readback is not implemented with a Comedi readback buffer.
- Timing is based on short sleeps and a status bit poll, with little defensive validation of returned data.

## Test/build signals
- Header marks the driver as `Stable`.
- The file is a compact, self-contained PCI Comedi module with one supported device ID.
- No explicit tests are embedded; behavior is signaled primarily through timeout return codes.
