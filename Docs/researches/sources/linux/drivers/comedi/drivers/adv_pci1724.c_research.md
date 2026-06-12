# Research: sources/linux/drivers/comedi/drivers/adv_pci1724.c

## Purpose
- Implements the Comedi PCI driver for the Advantech PCI-1724U 32-channel analog-output board.
- Exposes one normal AO subdevice plus two calibration subdevices for offset and gain programming.
- Uses the same low-level write path for normal output and calibration writes, with the operating mode stored in the subdevice private pointer.

## Important APIs and Data Structures
- `adv_pci1724_insn_write()`: waits for DAC idle, writes the composed control word, and updates readback.
- `adv_pci1724_dac_idle()`: polls the DAC busy status in the sync-control register.
- `adv_pci1724_ao_ranges`: defines the board’s nominal voltage/current/unitless ranges.
- The subdevice `private` pointer carries `PCI1724_DAC_CTRL_MODE_NORMAL`, `_OFFSET`, or `_GAIN`.

## Control Flow
- `adv_pci1724_auto_attach()` enables PCI, maps BAR2, logs the board ID, and allocates three subdevices.
- The normal AO subdevice is writable/readable through software readback and uses `PCI1724_DAC_CTRL_MODE_NORMAL`.
- The second and third subdevices are internal calibration subdevices for per-channel offset and gain writes.
- `adv_pci1724_insn_write()` disables synchronous mode before every write sequence, waits until the DAC is idle, pushes the new control word, and caches the last value per channel.

## Dependencies
- Uses Comedi PCI helpers from `comedi_pci.h`.
- Uses Comedi subdevice readback allocation for normal and calibration channels.
- Has no sibling helper dependency.

## Integration Points
- BAR2 provides the DAC, sync, EEPROM, and board-ID registers.
- Calibration is exposed directly to userspace as Comedi calibration subdevices rather than hidden behind driver-side automatic calibration logic.
- Board ID is logged with `dev_info()` but not used to alter behavior.

## Risks
- The driver writes raw offset and gain DAC values but does not implement full calibration workflows or validation.
- The file documents that calibration settings can materially distort nominal output ranges; incorrect calibration writes can produce surprising output.
- There is no command-streaming or synchronized-update API despite the presence of sync-related registers.
- The driver is effectively write-centric; readback is software state, not verified hardware state.

## Test/Build Signals
- Built as a PCI Comedi driver through `module_comedi_pci_driver(adv_pci1724_driver, adv_pci1724_pci_driver)`.
- The source labels the driver `Status: works`.
- Successful build requires standard Comedi PCI support only.
