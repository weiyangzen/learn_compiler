# Research: sources/linux/drivers/comedi/drivers/cb_pcimdda.c

## Purpose
`cb_pcimdda.c` is a dedicated driver for the PCIM-DDA06-16 analog output board. It supports six 16-bit AO channels plus an 8255 digital I/O block, with special handling for the board’s jumper-selected simultaneous-transfer mode.

## Important APIs/data structures
- `cb_pcimdda_ao_insn_write()`: writes AO values by sending LSB then MSB.
- `cb_pcimdda_ao_insn_read()`: triggers a simultaneous transfer by reading a channel, then returns Comedi readback values.
- `cb_pcimdda_auto_attach()`: enables PCI BAR3, allocates two subdevices, and initializes AO plus 8255 DIO.
- No custom private structure is needed because the driver is small and stateless beyond Comedi readback.

## Control flow
- Auto-attach enables the PCI device, sets `dev->iobase` from BAR3, allocates two subdevices, configures subdevice 0 as AO with readback storage, and initializes subdevice 1 as an 8255 DIO block.
- AO writes loop over `insn->n`, output the low byte then high byte to the selected channel offset, and cache the last value in `s->readback`.
- AO reads perform a hardware read from the AO register to trigger simultaneous transfer mode if the board jumper selected that mode, then reuse `comedi_readback_insn_read()` to report cached values.

## Dependencies
- Comedi PCI helpers and generic 8255 support.
- The driver assumes BAR3 contains the board register window and the 8255 block begins at offset `0x0c`.

## Integration points
- Registered as a Comedi PCI driver for a single PCI device ID.
- Uses `subdev_8255_io_init()` rather than custom DIO logic.
- Integrates with Comedi’s readback mechanism to make write-only DAC channels readable at the software level.

## Risks
- Hardware range selection is not software-readable; the driver assumes the factory default `+/-5V` range.
- Simultaneous-transfer behavior depends on a jumper that software cannot detect, so read semantics are partly coupled to board setup outside the kernel.
- Commands are not supported, so applications needing paced or buffered AO must use another board/driver.

## Test/build signals
- Source header marks status as `works`.
- The implementation is short, with few branches, so basic AO and 8255 smoke tests would cover most reachable logic.
- Standard PCI/module registration is present and there are no optional firmware or interrupt dependencies.
