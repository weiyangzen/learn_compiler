# Research: sources/linux/drivers/scsi/aic7xxx/aic7xxx_93cx6.h

## Purpose

This header defines the descriptor and access macros for 93C46/56/66 serial EEPROM support in the AIC7xxx driver. It exposes the read, write, and checksum APIs implemented by `aic7xxx_93cx6.c`.

## Important APIs/Data Structures

- `seeprom_chip_t` distinguishes C46-style 6-bit addresses from C56/C66-style 8-bit addresses.
- `struct seeprom_descriptor` stores the owning `ahc_softc`, register offsets, chip type, and bit masks for memory-select, ready, chip-select, clock, data-out, and data-in.
- `SEEPROM_INB`, `SEEPROM_OUTB`, `SEEPROM_STATUS_INB`, and `SEEPROM_DATA_INB` abstract EEPROM control, status, and data register access.
- Public APIs are `ahc_read_seeprom`, `ahc_write_seeprom`, and `ahc_verify_cksum`.

## Control Flow

The header has no standalone runtime flow. Callers populate a descriptor after acquiring EEPROM access, then pass it to the C implementation. The output macro writes the control register and flushes device writes so subsequent clock/status operations observe the expected sequence.

## Dependencies

The descriptor depends on `struct ahc_softc` and `struct seeprom_config` from `aic7xxx.h`. The macros require inline or external AHC register accessors `ahc_inb`, `ahc_outb`, and `ahc_flush_device_writes`.

## Integration Points

This file is included by `aic7xxx_93cx6.c` and by adapter-specific code that acquires/releases SEEPROM access. It provides the low-level contract used by board configuration parsing and proc/maintenance paths that read or update serial EEPROM contents.

## Risks

The descriptor is hardware-specific; wrong offsets or bit masks can corrupt EEPROM operations or drive the wrong adapter pins. `SEEPROM_OUTB` always flushes writes, which is required for ordering but can be costly. No timeout contract is expressed here, so the implementation's polling behavior must be considered by callers.

## Test/Build Signals

Build signals include successful compilation wherever the descriptor and APIs are referenced. Runtime signals include correct EEPROM detection, stable reads, successful checksum validation, and safe writes on adapters with both supported address widths.
