# Research: sources/linux/drivers/scsi/aic7xxx/aic79xx_proc.c

## Purpose

This file implements proc-style reporting and SEEPROM write support for the Linux AIC79xx driver. It formats controller, target negotiation, per-device queue state, and serial EEPROM contents for `show_info`, and validates/writes replacement SEEPROM data through `write_info`.

## Important APIs/Data Structures

- `ahd_calc_syncsrate` converts SCSI sync period factors to transfer frequency, using an exception table for FAST-160/80/40/20 factors.
- `ahd_format_transinfo` renders `struct ahd_transinfo` as speed, width, and PPR options.
- `ahd_dump_target_state` prints user/goal/current negotiation state and iterates visible LUNs under a target.
- `ahd_dump_device_state` prints Linux queue counters from `struct ahd_linux_device`.
- `ahd_proc_write_seeprom` validates size and checksum, acquires the SEEPROM, writes config words, and rereads the adapter copy.
- `ahd_linux_show_info` is the public show callback used by the Linux SCSI host template.

## Control Flow

For reads, `ahd_linux_show_info` emits the driver version, adapter description, core controller info, allocated SCB count, optional SEEPROM dump, and then target states for 8 or 16 targets depending on bus width. Each target fetches transfer info from the core and, if a Linux target exists, visits each LUN using `scsi_device_lookup_by_target`.

For writes, `ahd_proc_write_seeprom` locks and pauses the adapter if needed, saves modes, checks buffer length and checksum, acquires the serial EEPROM, allocates the in-memory config buffer if needed, writes channel-specific EEPROM words, rereads them, releases the EEPROM, restores modes, unpauses if it paused, and unlocks.

## Dependencies

The file depends on `aic79xx_osm.h` and `aic79xx_inline.h` for Linux platform data, locking, mode helpers, transinfo access, SEEPROM APIs, and constants. It uses Linux `seq_file`, SCSI target/device lookup, and printk diagnostics.

## Integration Points

`aic79xx_osm.c` wires `ahd_linux_show_info` and `ahd_proc_write_seeprom` into `aic79xx_driver_template`. The output reflects state initialized by PCI/SEEPROM parsing and updated by transport negotiation and command queueing.

## Risks

SEEPROM writes are hardware-sensitive and rely on caller-provided binary data matching `struct seeprom_config` exactly and passing checksum verification. The write path must restore modes and pause state on all exits. The show path looks up devices while dumping state and should avoid stale transport data assumptions. Speed formatting depends on period and PPR fields being sane.

## Test/Build Signals

Build signals include compatibility with current `seq_file` and SCSI proc/show callback expectations. Runtime signals include readable adapter reports, correct negotiation formatting, accurate queue counters, safe rejection of bad SEEPROM write sizes/checksums, successful valid writes on hardware with SEEPROM, and no lockup during proc access while I/O is active.
