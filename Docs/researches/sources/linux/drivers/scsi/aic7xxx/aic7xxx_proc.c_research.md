# Research: sources/linux/drivers/scsi/aic7xxx/aic7xxx_proc.c

## Purpose

This file implements the driver's proc-style diagnostic and SEEPROM write interface. It formats adapter, target, transfer-negotiation, queue, and serial EEPROM state for `show_info`, and provides a write path for replacing the adapter SEEPROM image.

## Important APIs/Data Structures

The public functions are `ahc_linux_show_info()` and `ahc_proc_write_seeprom()`. Static helpers include `ahc_calc_syncsrate()`, `ahc_format_transinfo()`, `ahc_dump_target_state()`, and `ahc_dump_device_state()`.

The file uses `struct seq_file` for output, `struct Scsi_Host` hostdata to recover `struct ahc_softc`, `struct ahc_transinfo` for user/goal/current transfer settings, `struct ahc_linux_device` for per-device queue counters, and `struct seeprom_descriptor` plus `struct seeprom_config` for serial EEPROM access.

## Control Flow

`ahc_linux_show_info()` prints driver version, adapter description, controller information, allocated SCB count, SG list length, and raw SEEPROM words when present. It then iterates target slots, mapping target indexes to channel A or B for twin-channel adapters, and calls `ahc_dump_target_state()`.

`ahc_dump_target_state()` fetches negotiation information for a target, prints user settings, and if a Linux `scsi_target` exists, also prints goal and current settings. It looks up each LUN with `scsi_device_lookup_by_target()` and dumps device queue state. `ahc_format_transinfo()` converts SCSI period factors into readable transfer rates, widths, DT flags, and offsets.

`ahc_proc_write_seeprom()` locks and pauses the adapter, validates that the write length equals `sizeof(struct seeprom_config)`, verifies checksum, prepares a SEEPROM descriptor for PCI or VL adapters, acquires the EEPROM if required, writes the new image, rereads it into `ahc->seep_config`, releases the EEPROM, unpauses, unlocks, and returns either the length written or an error.

## Dependencies

The file includes `aic7xxx_osm.h`, `aic7xxx_inline.h`, and `aic7xxx_93cx6.h`. It depends on core functions such as `ahc_fetch_transinfo()`, `ahc_controller_info()`, `ahc_verify_cksum()`, `ahc_acquire_seeprom()`, `ahc_write_seeprom()`, `ahc_read_seeprom()`, and `ahc_release_seeprom()`. It also depends on Linux SCSI target/device lookup and `seq_file` formatting.

## Integration Points

`aic7xxx_osm.c` wires this file into `aic7xxx_driver_template` through `.show_info` and `.write_info`. The SEEPROM write path shares register constants and access conventions with `aic7xxx_pci.c`. The displayed queue counters come from `struct ahc_linux_device`, which is allocated as SPI transport device data in the OS module.

## Risks

The SEEPROM write path can persistently change adapter behavior, so length and checksum checks are critical. It pauses hardware while writing and must always unpause and unlock on every exit path. It allocates `ahc->seep_config` if missing and assumes the write buffer is a full `struct seeprom_config`. The LUN dump path obtains `scsi_device` references with `scsi_device_lookup_by_target()` but does not visibly release them in this file, which is a point to inspect against the kernel API version.

## Test/Build Signals

Build signals include successful compilation with proc/show-info hooks available in the SCSI host template. Runtime signals include readable `/proc` output, accurate transfer-rate formatting for async, narrow/wide, DT, and offset combinations, successful rejection of malformed SEEPROM writes, successful EEPROM update and reread on supported PCI/VL adapters, and stable behavior when no SEEPROM is present.
