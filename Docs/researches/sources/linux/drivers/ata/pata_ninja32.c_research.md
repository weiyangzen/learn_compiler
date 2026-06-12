# Research: sources/linux/drivers/ata/pata_ninja32.c

## Purpose
- Supports Ninja32/CardBus-style ATA controllers that expose a nonstandard BAR0 register layout rather than generic PCI IDE semantics.
- Provides just enough custom logic to program the chipset, map the taskfile/BMDMA windows, and maintain correct PIO timing around device selection.

## Important APIs and Data Structures
- `ninja32_set_piomode()` writes the controller’s timing register at BAR0 `+0x1f` and caches the currently programmed device in `ap->private_data`.
- `ninja32_dev_select()` restores a safe default timing, performs device selection, and then reapplies the selected device’s PIO timing when switching devices.
- `ninja32_program()` writes the controller’s miscellaneous enable/wait/interrupt control registers.
- `ninja32_port_ops` inherits from `ata_bmdma_port_ops` and only customizes device select, cable detect, PIO setup, and 32-bit PIO data transfer.

## Control Flow
- Probe in `ninja32_init_one()` allocates a one-port host, enables the PCI device, maps BAR0, sets DMA mask and bus mastering, and constructs the taskfile/control/BMDMA addresses from fixed offsets within BAR0.
- After port wiring, `ninja32_program()` initializes interrupt and DMA-control state, and the host is activated with `ata_bmdma_interrupt`.
- During normal operation, libata PIO mode changes update the timing byte, and command issue triggers `ninja32_dev_select()` as needed so the right timing is loaded before a different drive is addressed.
- Resume uses `ninja32_reinit_one()` to restore PCI state, rerun `ninja32_program()`, and resume the host.

## Dependencies
- Depends on PCI MMIO resource mapping, libata BMDMA helpers, and 32-bit data-transfer support.
- Assumes BAR0 always contains the custom register layout documented in the file header comments.

## Integration Points
- Integrates with libata through `ATA_BMDMA_SHT(DRV_NAME)`, host activation, and standard PCI remove/PM helpers.
- Uses nonstandard register offsets, so the driver itself performs the translation from BAR0 into libata IO-port fields.

## Risks
- The controller layout is only partly documented; several initialization writes are marked unknown, so future refactors should preserve them carefully.
- Timing is shared enough that device switching must reprogram the active timing byte or the wrong drive may see stale settings.
- Remove lacks explicit deprogramming of controller state, as noted by the in-source FIXME.

## Test/Build Signals
- Build coverage includes probe, BAR mapping, and PM resume code.
- Runtime signals are successful `ninja32_program()` initialization and stable master/slave device switching with correct PIO timing reload.
- There are no selftests; meaningful validation requires a CardBus/Ninja32 device and mixed-device access patterns.
