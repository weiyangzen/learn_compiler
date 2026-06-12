# Research: sources/linux/drivers/comedi/drivers/adv_pci1723.c

## Purpose
- Implements the Comedi PCI driver for the Advantech PCI-1723 analog-output board.
- Exposes one 8-channel 16-bit analog-output subdevice and one 16-channel grouped DIO subdevice.
- Resets analog outputs to a known synchronous 0V state during attach.

## Important APIs and Data Structures
- `pci1723_ao_insn_write()`: writes raw 16-bit DAC values and updates Comedi readback.
- `pci1723_dio_insn_config()`: configures DIO direction per 8-bit group.
- `pci1723_dio_insn_bits()`: updates output state and reads back current DIO data.
- `pci1723_auto_attach()`: initializes AO state, disables synchronous mode after reset, and snapshots DIO direction/state.

## Control Flow
- Auto-attach enables PCI, maps BAR2, allocates two subdevices, and creates software readback for the AO channels.
- During attach the driver forces synchronous AO mode, resets every channel to the default range and midscale (`0x8000`), then strobes all outputs together.
- After initialization it switches back to asynchronous output mode so later writes update immediately.
- DIO configuration treats channels 0-7 and 8-15 as two coupled direction groups.
- DIO read/write operations use the board’s single data register and Comedi’s software `io_bits`/`state` tracking.

## Dependencies
- Uses Comedi PCI helpers from `comedi_pci.h`.
- Uses Comedi digital-I/O helpers like `comedi_dio_insn_config()` and readback allocation.
- Has no local helper-file dependency.

## Integration Points
- BAR2 hosts AO, DIO, and board-ID registers.
- AO readback is synthetic; the driver does not fetch previously programmed DAC values from hardware.
- Attach-time initialization chooses a known analog baseline instead of preserving prior board state.

## Risks
- The file’s TODO list is significant: current-output ranges are not added to the AO subdevice, start-up calibration/range state is not read back, and calibration support is unimplemented.
- Any users expecting persistent AO outputs across driver reloads will see a forced reset to 0V on attach.
- DIO direction is only configurable in 8-bit groups, which can surprise callers attempting per-line direction changes.

## Test/Build Signals
- Built as a PCI Comedi driver through `module_comedi_pci_driver(adv_pci1723_driver, adv_pci1723_pci_driver)`.
- The source labels the driver `Status: works`.
- Build requires standard Comedi PCI and DIO support only.
