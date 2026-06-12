# Research: sources/linux/drivers/comedi/drivers/adv_pci1720.c

## Purpose
- Implements the Comedi PCI driver for the Advantech PCI-1720 isolated analog-output board.
- Exposes 4 analog-output channels and a small digital-input view of the board ID switch.
- Keeps the board in immediate-update mode and intentionally does not manage synchronized output mode.

## Important APIs and Data Structures
- `pci1720_ao_insn_write()`: sets the per-channel range, writes the DAC value bytes, and updates software readback.
- `pci1720_di_insn_bits()`: reads the 4-bit board ID switch.
- `pci1720_auto_attach()`: enables the PCI device, creates the AO/DI subdevices, and disables synchronized updates.
- `pci1720_ao_range`: maps the four supported voltage ranges.

## Control Flow
- Auto-attach enables the device, maps BAR2, allocates two subdevices, and disables sync mode via `PCI1720_SYNC_CTRL_REG`.
- AO writes always program the selected channel’s range before emitting DAC LSB/MSB bytes.
- A short sleep follows each DAC write because the hardware conversion time is documented as 2 microseconds.
- The DI subdevice is read-only and surfaces the hardware board-ID switch.

## Dependencies
- Uses Comedi PCI helpers from `comedi_pci.h`.
- Uses standard Comedi readback allocation for AO state.
- Has no sibling helper-file dependency.

## Integration Points
- BAR2 is the only device register window used here.
- The DI subdevice is not a general-purpose digital input port; it is a board-identification mechanism for multi-board deployments.
- The attach path deliberately avoids resetting AO outputs so hardware “hot reset” jumper behavior remains meaningful.

## Risks
- The file advertises the driver as untested.
- Synchronized output mode exists in hardware but is explicitly unsupported.
- Current-sink operation depends on board jumpers and the 0-5V range choice; the driver does not validate jumper state.
- The top-level comment contains a likely device-name typo (`PCI-7120U` instead of `PCI-1720U`), so downstream documentation should not rely on that string blindly.

## Test/Build Signals
- Built as a PCI Comedi driver through `module_comedi_pci_driver(adv_pci1720_driver, adv_pci1720_pci_driver)`.
- The source labels the driver `Status: untested`.
- Successful build requires only Comedi PCI support; there is no IRQ or DMA path here.
