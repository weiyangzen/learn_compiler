# Research: sources/linux/drivers/scsi/aic7xxx/aic7xxx_93cx6.c

## Purpose

This file implements bit-banged access to 93C46/56/66-family serial EEPROMs used by AIC7xxx adapters. It provides read, write, and checksum verification routines over descriptor-supplied control/status/data register bits.

## Important APIs/Data Structures

- `struct seeprom_cmd` stores opcode bit sequences for EEPROM commands.
- Static command descriptors define EWEN, EWDS, READ, and WRITE opcodes for short C46 and long C56/C66 address formats.
- `send_seeprom_cmd` clocks a command sequence while chip-select is active.
- `reset_seeprom` toggles chip-select/clock to return the EEPROM to an idle command state.
- `ahc_read_seeprom` reads 16-bit words from a start address.
- `ahc_write_seeprom` write-enables the chip, writes 16-bit words, waits for completion, and disables writes.
- `ahc_verify_cksum` validates `struct seeprom_config` by summing words and comparing the stored checksum.

## Control Flow

Reads loop over each requested EEPROM word, send the read opcode, clock out a 6-bit or 8-bit address depending on `sd_chip`, then clock in the leading zero plus 16 data bits. Writes first choose the correct EWEN/EWDS command for the chip, write-enable the EEPROM, loop through addresses sending the write opcode, address, and data bits, poll data-in until the device reports completion, then write-disable the EEPROM.

## Dependencies

The implementation includes `aic7xxx_osm.h`, `aic7xxx_inline.h`, and `aic7xxx_93cx6.h`. Actual register I/O is delegated to macros in the header, which call `ahc_inb`, `ahc_outb`, and `ahc_flush_device_writes` on the `struct ahc_softc` stored in the descriptor.

## Integration Points

AHC front-end code uses these routines after acquiring a serial EEPROM descriptor. The checksum helper is shared with config parsing paths that validate EEPROM data before applying host adapter, target, and BIOS settings.

## Risks

The code busy-waits on ready and write-complete signals; if hardware is absent or signals are misdescribed, it can spin indefinitely. Address length is determined solely by `sd_chip`, so descriptor mistakes read/write the wrong locations. Writes alter persistent adapter configuration and rely on prior checksum validation by callers. Timing depends on register flushes and clock pulses being sufficient on the host platform.

## Test/Build Signals

Build signals include availability of AHC I/O helpers and `struct seeprom_config`. Runtime signals include successful EEPROM reads with valid checksums, reliable writes followed by reread verification, no hangs during ready polling, and correct behavior for both C46 and C56/C66 address widths.
