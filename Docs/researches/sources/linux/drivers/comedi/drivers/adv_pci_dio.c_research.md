# Research: sources/linux/drivers/comedi/drivers/adv_pci_dio.c

## Purpose
- Implements a shared Comedi PCI driver for a wide range of Advantech digital-I/O boards.
- Describes each supported board declaratively and builds DI, DO, 8255, BoardID, timer, and IRQ subdevices from that table.
- Provides simple edge-triggered asynchronous command support for boards with dedicated IRQ-input descriptions.

## Important APIs and Data Structures
- `struct dio_boardtype`: the core descriptor for subdevice layout, register offsets, ID register presence, timer base, and access width.
- `struct pci_dio_dev_private_data`: tracks board type, first IRQ subdevice index, interrupt-enable state, and edge-polarity state.
- `struct pci_dio_sd_private_data`: per-IRQ-subdevice state with a spinlock, source register offset, and `cmd_running` flag.
- `pci_dio_auto_attach()`: instantiates subdevices from the board descriptor and requests IRQs where applicable.
- `pci_dio_interrupt()` and `process_irq()`: collect PCI-173x interrupt flags and push sampled port data into Comedi buffers.
- `pci_dio_asy_cmdtest()`, `pci_dio_asy_cmd()`, and `pci_dio_asy_cancel()`: implement the lightweight async DI-on-edge interface.

## Control Flow
- Probe chooses a board type from PCI IDs, with `pci_dio_override_cardtype()` optionally upgrading a PCI-1753 into PCI-1753E by probing expansion-board behavior.
- `pci_dio_auto_attach()` enables PCI, selects the relevant BAR, resets board-specific interrupt/freeze defaults, optionally requests the IRQ, and allocates the declared subdevices.
- DI and DO subdevices use byte- or word-wide `insn_bits` handlers depending on the board’s width flag.
- 8255-backed boards delegate setup to `subdev_8255_io_init()`.
- Boards with an ID register get a dedicated internal DI subdevice exposing the 4-bit board ID.
- Boards with a timer register get a Comedi 8254 subdevice.
- IRQ subdevices are appended after the functional I/O subdevices; on supported boards their commands program rising/falling edge selection and enable the corresponding interrupt source.

## Dependencies
- Uses Comedi PCI helpers, Comedi 8255 helpers, and optional Comedi 8254 helpers.
- Depends on per-board register conventions encoded directly in this file.
- Does not use sibling helper files; all board composition logic is local.

## Integration Points
- Most boards use BAR2; PCI-1736 uses BAR0.
- IRQ command support is wired around the PCI-173x interrupt-enable/flag model and the `sdirq[]` board description entries.
- A BoardID subdevice is exposed as an internal DI block where the hardware provides an ID register.
- Temporary direct PCI enable/request-region work in `pci_dio_override_cardtype()` is used only for card-type disambiguation.

## Risks
- The file labels the driver as untested despite the broad board matrix.
- Behavioral coverage is uneven because many supported boards differ only by descriptor data; subtle hardware differences may hide in reset defaults or register widths.
- Async IRQ support is tightly coupled to the `sdirq` descriptors and the PCI-173x interrupt register model.
- PCI-1753E detection relies on temporary register writes modeled after a vendor driver and may be fragile if hardware revisions differ.

## Test/Build Signals
- Built as a PCI Comedi driver through `module_comedi_pci_driver(adv_pci_dio_driver, adv_pci_dio_pci_driver)`.
- The source labels the driver `Status: untested`.
- Build requires Comedi PCI support and optionally 8255/8254 support depending on enabled board types.
