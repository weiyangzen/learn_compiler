# Research: sources/linux/drivers/comedi/drivers/amplc_pci263.c

## Purpose

This driver supports the Amplicon PCI263 relay board. It exposes one Comedi digital-output subdevice whose 16 bits correspond to reed relays, with software readback initialized from the hardware’s current output state.

## Important APIs/Data Structures

- `pci263_do_insn_bits()` is the core data-path function. It updates Comedi DIO state, writes low and high output bytes to the two relay registers, and returns the current cached state.
- `pci263_auto_attach()` enables the PCI device, assigns BAR2 as `dev->iobase`, allocates one subdevice, and initializes its capability flags and callbacks.
- The subdevice is configured as `COMEDI_SUBD_DO` with `range_digital`, 16 channels, and `pci263_do_insn_bits()` as its bitwise instruction handler.
- PCI driver registration is handled by `amplc_pci263_pci_probe()` and `module_comedi_pci_driver(...)`.

## Control Flow

- Probe matches Amplicon device ID `0x000c` and dispatches through `comedi_pci_auto_config()`.
- `pci263_auto_attach()` enables PCI resources, points `dev->iobase` at BAR2, allocates one subdevice, and fills in the DIO metadata.
- The attach path also reads both relay output registers and seeds `s->state`, so subsequent readback reflects the hardware’s power-on or previous state.
- A userspace `insn_bits` request enters `pci263_do_insn_bits()`, which uses `comedi_dio_update_state()` to detect changed output bits, writes changed bytes to the relay registers, and returns the final state in `data[1]`.
- Cleanup is delegated to `comedi_pci_detach`.

## Dependencies

- Comedi PCI core from `<linux/comedi/comedi_pci.h>`.
- Standard Comedi DIO helpers such as `comedi_dio_update_state()`.
- Kernel module support.

## Integration Points

- The driver integrates with Comedi solely as a digital-output subdevice; there is no interrupt path, no timer integration, and no secondary helper layer.
- Relay state persistence across attach depends on reading the hardware registers into `s->state` before any writes occur.
- PCI bus integration is minimal and uses Comedi’s automatic PCI configuration hooks.

## Risks

- This driver assumes the register contents accurately represent current relay state; if hardware latches differ from readable register state, the initial software cache could be wrong.
- There is no explicit debounce or timing logic around relay actuation, so clients must tolerate the mechanical nature of reed relays themselves.
- Because all writes are byte-split across two registers, partial update issues could matter if future changes remove the current single-state cache behavior.

## Test/Build Signals

- Build signal: the file should compile as a simple Comedi PCI driver and register through `module_comedi_pci_driver(amplc_pci263_driver, amplc_pci263_pci_driver)`.
- Attach signal: probe should create exactly one DO subdevice with 16 channels.
- Behavioral signal: `insn_bits` should both drive relay outputs and return the current 16-bit state consistently.
- Failure signal: most failures will be PCI enable or subdevice allocation errors rather than runtime logic faults.
