# Research: sources/linux/drivers/scsi/aic7xxx/aic7xxx_pci.c

## Purpose

This file contains product-specific PCI probe and attach logic for AIC7xxx-family controllers. It maps PCI IDs to controller descriptions and setup routines, configures common PCI hardware state, reads SEEPROM or BIOS-scratch configuration, controls termination, probes external SCB RAM, handles PCI error interrupts, restores PCI state on resume, and defines per-chip feature/bug setup functions.

## Important APIs/Data Structures

The central data structure is `ahc_pci_ident_table`, an array of `struct ahc_pci_identity` entries keyed by composed 64-bit PCI/subsystem IDs and masks. Each entry provides a human-readable name and setup callback. The public entry points used by the Linux PCI glue are `ahc_find_pci_device()`, `ahc_pci_config()`, `ahc_pci_test_register_access()`, `ahc_acquire_seeprom()`, `ahc_release_seeprom()`, and `ahc_pci_resume()`.

The file defines ID-field macros for Adaptec vendor `0x9005` device and subsystem encodings, PCI config register constants such as `DEVCONFIG`, and chip setup callbacks like `ahc_aic785X_setup()`, `ahc_aic7892_setup()`, `ahc_aic7899_setup()`, and board wrappers for 394x/398x/494x channel mapping.

## Control Flow

`ahc_find_pci_device()` reads vendor, device, subsystem vendor, and subsystem device IDs, composes a 64-bit ID, rejects disabled second functions when valid subdevice metadata says multifunction is off, and scans the identity table. Entries with `name == NULL` are exclusions, such as SISL/AAC-on-motherboard controllers.

`ahc_pci_config()` runs the matched setup callback, marks the adapter as PCI, sets power state D0, maps registers, disables interrupts, configures `DEVCONFIG`, enables bus mastering, initializes core softc state, records bus callbacks, resets the chip, configures Ultra2/DT control registers, handles cache and retry quirks, checks Ultra resistor validity, reads SEEPROM and termination information through `check_extport()`, probes external SCB RAM, saves reset/resume register state, runs `ahc_init()`, and finally maps the IRQ.

`check_extport()` tries SEEPROM access, falls back to BIOS scratch data with an `ADPT` signature, parses EEPROM contents with `ahc_parse_pci_eeprom()`, and controls termination with `configure_termination()`. Termination detection differs for newer termination control, SPIO-capable low-cost chips, and older board-control logic. `ahc_probe_ext_scbram()` tests whether external SCB SRAM exists, whether parity and fast timing work, and whether large SCBs can be used.

## Dependencies

This file includes `aic7xxx_osm.h`, `aic7xxx_inline.h`, `aic7xxx_93cx6.h`, and `aic7xxx_pci.h`. It calls Linux-facing wrappers for PCI config, register mapping, interrupt mapping, and byte I/O, but most higher-level operations are core driver calls such as `ahc_softc_init()`, `ahc_reset()`, `ahc_init()`, `ahc_chip_init()`, `ahc_probe_scbs()`, `ahc_read_seeprom()`, and `ahc_verify_cksum()`.

## Integration Points

`aic7xxx_osm_pci.c` depends on this file to identify and configure matched devices. The hardware feature and bug flags selected here directly influence core sequencer initialization, SCB layout, negotiation capabilities, DMA behavior, and Linux host capacity. `aic7xxx_proc.c` uses SEEPROM concepts and register constants that align with this file's configuration path.

## Risks

The identity table mixes exact board IDs, masked generic IDs, and exclusion entries; ordering matters. SEEPROM parsing modifies hardware registers and driver flags, so checksum or format mistakes can lead to wrong SCSI IDs, parity, disconnection, Ultra, BIOS, or termination behavior. Termination logic encodes board-specific cable-detection assumptions and has explicit illegal-cable handling. External SRAM probing intentionally triggers and clears parity-related status and must leave sequencer parity handling in a safe state. PCI parity-error handling disables checking after a threshold, which hides later hardware faults.

## Test/Build Signals

Build signals include successful linking with the OS PCI file and generated core register definitions. Runtime signals include correct adapter description selection, reliable register-access test, expected SEEPROM read logs or default fallback, sane cable/termination messages under verbose mode, stable SCB count after external SRAM probing, successful `ahc_init()`, IRQ registration, and resume tests showing restored PCI config and termination state.
