# Research: sources/linux/drivers/ata/pata_triflex.c

## Purpose
This file drives the Compaq TriFlex PATA controller. The main driver responsibility is managing per-device timing registers that must switch between PIO and DMA settings at DMA start/stop time.

## Important APIs/data structures
- `triflex_prereset()`: validates port enable bits in PCI config register `0x80` before standard SFF prereset.
- `triflex_load_timing()`: central timing programmer that maps transfer mode constants to a 16-bit timing encoding and inserts that encoding into the per-channel dword.
- `triflex_set_piomode()`: loads PIO timing as the resting configuration.
- `triflex_bmdma_start()` / `triflex_bmdma_stop()`: swap timing to DMA mode for the active command and restore the configured PIO timing when DMA ends.
- `triflex_port_ops`: derived from `ata_bmdma_port_ops` with 40-wire cable assumption and custom timing callbacks.

## Control flow
`triflex_init_one()` constructs a simple `ata_port_info` profile with PIO4 and MWDMA2 support and registers through `ata_pci_bmdma_init_one()`. During runtime, libata calls `triflex_set_piomode()` when modes are configured. DMA transfers then use `triflex_bmdma_start()` to rewrite channel timing to the active device's DMA mode immediately before `ata_bmdma_start()`, and `triflex_bmdma_stop()` restores the PIO timing after the DMA engine stops. Suspend is customized to save state without powering the device down because firmware expects IDE accessibility.

## Dependencies
- PCI config space access.
- libata BMDMA core and generic SFF prereset.
- PCI suspend state save helper `pci_save_state()`.

## Integration points
- Registered as PCI driver `pata_triflex` for `PCI_DEVICE_ID_COMPAQ_TRIFLEX_IDE`.
- Uses generic libata resume path but a custom suspend hook that intentionally avoids disabling the controller.
- Reports a fixed 40-wire cable model through `ata_cable_40wire`.

## Risks
- Timing correctness depends on disciplined DMA start/stop transitions because PIO and DMA timings do not coexist.
- The mode mapping uses a manual `switch` over transfer constants and calls `BUG()` on unexpected speeds.
- Vendor documentation is noted as unavailable, so the programming model is based on reverse-engineered or legacy behavior.

## Test/build signals
- Simple PCI/libata module with one capability profile.
- Supports `ATA_PIO4` and `ATA_MWDMA2`, no UDMA.
- Suspend path comments document BIOS coupling, which is a clear platform-integration signal.
