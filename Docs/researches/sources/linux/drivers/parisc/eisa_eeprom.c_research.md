# Research: sources/linux/drivers/parisc/eisa_eeprom.c

## Purpose
`eisa_eeprom.c` exposes the PA-RISC EISA configuration EEPROM as a read-only misc character device named `eisa_eeprom`. It lets userspace inspect the firmware-provided EISA EEPROM contents after `eisa.c` has mapped the hardware address.

## Important APIs/Data Structures
- `eisa_eeprom_fops` implements `llseek`, `read`, `open`, and `release` for the misc device.
- `eisa_eeprom_dev` registers minor `EISA_EEPROM_MINOR` and name `eisa_eeprom`.
- `eisa_eeprom_addr` is an external mapped MMIO pointer supplied by `eisa.c`.
- `HPEE_MAX_LENGTH` bounds all seeks and reads.

## Control Flow
Module initialization checks that `eisa_eeprom_addr` is non-null, then registers the misc device. Opens reject write mode. Reads clamp the request to the fixed EEPROM length, allocate a temporary kernel buffer, copy one byte at a time from MMIO with `readb()`, advance the file position, then copy the buffer to userspace. `fixed_size_llseek()` constrains seeks to the EEPROM length.

## Dependencies
This file depends on the EISA adapter driver to map and publish `eisa_eeprom_addr`. It uses Linux miscdevice, file operations, slab allocation, user copy helpers, and PA-RISC/EISA EEPROM constants from `asm/eisa_eeprom.h`.

## Integration Points
The misc device becomes available only after EISA adapter probing mapped the EEPROM. Its raw bytes are the same configuration data consumed internally by `eisa_enumerator.c`, making the device useful for debugging the enumerator and firmware configuration.

## Risks
Reads allocate `count` bytes after clamping, so large but valid reads can still allocate up to the EEPROM size. The function advances `*ppos` while filling the temporary buffer, even if `copy_to_user()` later fails. The device has no remove path because initialization is one-shot and tied to boot-time EISA hardware.

## Test/Build Signals
Build requires EISA EEPROM constants and miscdevice support. Runtime signals include successful misc registration, the info log showing the mapped EEPROM address, correct EOF behavior at `HPEE_MAX_LENGTH`, write-open rejection, and byte-for-byte agreement between `/dev/eisa_eeprom` reads and the enumerator's parsed slots.
