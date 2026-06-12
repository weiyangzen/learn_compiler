# Research: sources/linux/drivers/scsi/aic7xxx/aic79xx_pci.c

## Purpose

This file contains product-specific PCI probe and attach logic for AIC7901/AIC7901A/AIC7902 Ultra320 controllers. It maps PCI IDs to chip setup functions, configures bus mode and hardware features, reads SEEPROM/VPD or fallback NVRAM configuration, sets termination, tests register access, handles PCI/PCI-X error interrupts, and records suspend/resume PCI state.

## Important APIs/Data Structures

- `ahd_pci_ident_table` maps full 64-bit PCI/subsystem IDs and masks to product names and setup callbacks.
- `ahd_find_pci_device` composes and masks the PCI identity, including masking HostRAID/IROC bits, then returns the matching identity.
- `ahd_pci_config` is the main attach routine for core hardware setup.
- `ahd_pci_test_register_access` validates register mapping and detects broken memory-mapped access.
- `ahd_check_extport` reads VPD and SEEPROM, falls back to scratch-RAM BIOS data, validates checksums, and applies defaults.
- `ahd_configure_termination` programs termination and STPWLEVEL from config data and flexport state.
- `ahd_pci_intr` and `ahd_pci_split_intr` decode and clear PCI/PCI-X error status.

## Control Flow

After Linux PCI probe selects an identity, `ahd_pci_config` records the description, marks HP boards, runs the chip-specific setup callback, identifies PCI versus PCI-X mode, powers the device to D0, maps registers, enables high-address DAC if needed, enables bus mastering, initializes the softc, installs the PCI interrupt handler, resets the chip, reads cacheline size, reads external configuration, runs core initialization, and maps the IRQ.

External configuration first tries to acquire the SEEPROM and read VPD and channel-specific `seeprom_config`. If that fails, it looks for BIOS signatures in SCB scratch RAM and reconstructs config words. If no valid config exists, it applies defaults. Termination is then programmed using manual or auto-sensed control bits.

PCI error handling reads latched status across data FIFO, SG, CMC, overlay, MSI, and target sources, prints decoded messages, clears device and PCI status, restores modes, and unpauses the controller. Chip setup rejects unsupported early revisions and sets feature and bug flags for revision A versus B/newer silicon.

## Dependencies

This file depends on the Linux OSM layer for PCI config reads/writes, register mapping, power changes, and IRQ mapping. It uses core AHD register definitions, SEEPROM/VPD routines, flexport helpers, reset/init helpers, and feature/bug flags from the included AHD headers.

## Integration Points

`aic79xx_osm_pci.c` calls `ahd_find_pci_device` and `ahd_pci_config` during probe. The bus interrupt function installed here is called by core interrupt handling. Proc and OSM code later observe the SEEPROM-derived settings, negotiated features, adapter flags, and description established by this file.

## Risks

Hardware revision handling is dense and depends on exact bug flags; a wrong flag can break command delivery or workaround behavior. Register mapping tests intentionally write SRAM and clear PCI error latches, so mode restoration must be correct. SEEPROM fallback from scratch RAM assumes valid BIOS layout and endian reconstruction. Termination programming can affect physical bus reliability. PCI-X split and parity error handlers clear hardware state after reporting, so missing a status bit could hide recurring faults.

## Test/Build Signals

Build signals include valid references to PCI constants, AHD flags, register names, and external core routines. Runtime signals include successful attach on each supported PCI ID, correct product description, reliable MEMIO/PIO register access, valid SEEPROM or default configuration, correct termination logs under verbose mode, no persistent PCI error interrupts, and successful suspend/resume restoration.
