# Research: sources/linux/drivers/gpib/tnt4882/tnt4882_gpib.c

## Purpose
This file implements National Instruments TNT4882/NAT4882/NEC7210-compatible GPIB board support across PCI, ISA/ISAPnP, and optional PCMCIA variants. It wraps the shared NEC7210 library, adds TNT4882/TNT5004 register handling and accelerated FIFO transfers, uses the MITE helper for NI PCI BAR mapping, and registers multiple `gpib_interface` names.

## Important APIs/data structures
- `struct tnt4882_priv` embeds `struct nec7210_priv` and stores optional MITE and PnP device pointers, IRQ, TNT interrupt masks, and auxiliary register G bits.
- `tnt_readb()` and `tnt_writeb()` abstract normal versus paged access for TNT4882/TNT5004/NAT4882/NEC7210 layouts.
- Accelerated transfer functions `tnt4882_accel_read()`, `tnt4882_accel_write()`, and `tnt4882_command()` use TNT FIFO/counter registers.
- Unaccelerated wrappers delegate to NEC7210 helpers.
- Attach/detach families include PCI, ISA/ISAPnP, and optional PCMCIA paths.
- Multiple `gpib_interface` objects expose names such as `ni_pci`, `ni_pci_accel`, `ni_isa`, `ni_nat4882_isa`, `ni_nec_isa`, and accel variants.

## Control flow
Module initialization registers a PCI driver, then registers ISA, PCI, and optional PCMCIA GPIB interfaces with unwind labels on failure, then calls `mite_init()` to populate the PCI list. Module exit unregisters interfaces, optional PCMCIA driver, MITE state, and the PCI driver.

PCI attach allocates private state, initializes NEC7210 MMIO callbacks, searches the MITE list for an unused matching PCI device ID and optional bus/slot filters, calls `mite_setup()`, uses `daq_io_addr` as register base, requests IRQ, detects TNT4882 versus TNT5004 from `CSR`, and calls `tnt4882_init()`. ISA attach optionally discovers ISAPnP resources, reserves an I/O region, maps it with `ioport_map()`, requests IRQ, and initializes the chip.

`tnt4882_init()` resets Turbo488 state, enters 7210 mode, configures one-chip mode for TNT4882/TNT5004, resets and onlines the NEC7210 layer, enables interrupt pass-through, forces initial RFD holdoff, configures AUXG, and enables IFC/ATN-related interrupts. Accelerated reads/writes configure FIFO direction, counters, interrupt masks, wait for FIFO/done/END/error state, drain or fill FIFO, stop transfers, force pending interrupt handling, and report counts.

## Dependencies
- `nec7210.h` supplies most GPIB controller operations and state bits.
- `gpibP.h` supplies GPIB board/config structures, driver registration, events, status bits, and wait queues.
- `tnt4882_registers.h` supplies TNT-specific register offsets and bit definitions.
- `mite.h`/`mite.c` provide PCI MITE discovery, setup, IRQ/device ID access, and BAR mappings.
- Kernel subsystems used include PCI, ISA I/O ports, ISAPnP, optional PCMCIA, IRQ handling, MMIO, and delays.

## Integration points
- Kbuild links this with `mite.o` into `tnt4882.o` when `CONFIG_GPIB_NI_PCI_ISA` is enabled.
- `gpib_register_driver()` publishes multiple board-type names to the GPIB core.
- `pci_register_driver()` supplies PCI modalias/device-table integration, though real GPIB binding occurs through GPIB attach and the MITE list.
- Optional PCMCIA code registers a `pcmcia_driver` and uses `curr_dev` to bind a configured card to later GPIB attach.

## Risks
- Many attach failure paths do not unwind private allocation, requested regions, mapped I/O, IRQs, PnP activation, or MITE setup.
- `ni_isa_attach_common()` maps the I/O region into `nec_priv->mmiobase` but does not assign `nec_priv->iobase`; detach conditionals based on `iobase` may skip reset/release.
- PCI probe is a stub returning success; real binding is indirect through `mite_init()` and GPIB attach.
- `mite_init()` is called after GPIB interface registration, leaving a narrow window where attach sees no `mite_devices`.
- Accelerated FIFO paths are sensitive to interrupt masking, state bits, and forced internal interrupt handling.
- Optional PCMCIA code uses a single global `curr_dev`, which is fragile for multiple cards or concurrent attach/removal.

## Test/build signals
- Built as part of composite `tnt4882.o` with `mite.o`.
- Compile variants should cover base PCI/ISA and optional `CONFIG_GPIB_PCMCIA`.
- Runtime validation should cover PCI MITE discovery, ISA configured-base and ISAPnP attach, TNT4882/TNT5004 detection, accelerated transfers including END/EOI/timeouts, interrupt delivery, detach/re-attach cleanup, and module init unwind failures.
