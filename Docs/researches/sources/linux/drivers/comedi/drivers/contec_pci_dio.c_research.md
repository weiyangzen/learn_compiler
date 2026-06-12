# Research: sources/linux/drivers/comedi/drivers/contec_pci_dio.c

## Purpose
`contec_pci_dio.c` is a minimal PCI Comedi driver for the Contec PIO1616L digital I/O board. It exposes one 16-bit digital input subdevice and one 16-bit digital output subdevice.

## Important APIs/data structures
- `contec_di_insn_bits()`: reads the 16-bit DI register.
- `contec_do_insn_bits()`: updates cached DO state and writes the 16-bit DO register.
- `contec_auto_attach()`: enables the PCI device, sets BAR0 as `dev->iobase`, allocates the two subdevices, and wires their handlers.
- No custom private data is required.

## Control flow
- PCI auto-attach enables the device, records BAR0, allocates two subdevices, then initializes subdevice 0 as read-only DI and subdevice 1 as write-only DO.
- The DO handler uses `comedi_dio_update_state()` to merge masks into `s->state`, writes the result to hardware if changed, and returns the software state in `data[1]`.
- The DI handler simply reads the 16-bit input register and returns it.

## Dependencies
- Comedi PCI helpers from `linux/comedi/comedi_pci.h`.
- Standard PIO word access with `inw()` / `outw()`.

## Integration points
- Registered through `module_comedi_pci_driver()` with a single PCI ID.
- Fits directly into Comedi’s standard DI/DO insn model with no command support and no auxiliary helper modules.

## Risks
- The implementation is intentionally thin, so any board-specific quirks beyond the two register addresses are not handled here.
- DO readback is software-cached state, not a hardware verification read.

## Test/build signals
- Source metadata marks status as `works`.
- The small code size and simple attach path mean a basic PCI probe plus DI/DO smoke test would exercise nearly all logic.
- There are no firmware, interrupt, DMA, or timer dependencies.
