# Research: sources/linux/include/linux/spi/eeprom.h

## Purpose
This header defines platform data for AT25-like SPI EEPROMs.

## Important APIs/data structures
`struct spi_eeprom` contains byte length, name, write page size, protocol flags, and a context pointer. Flags encode one-, two-, or three-byte addressing, read-only behavior, and EEPROMs that use instruction bit 3 as an extra address bit.

## Control flow
Board code supplies a `spi_eeprom` object as platform data. The AT25 driver uses the metadata to size the memory, choose address formatting, page writes, and optionally disallow writes.

## Dependencies
It includes `linux/memory.h` and relies on kernel integer types.

## Integration points
The structure integrates SPI EEPROM chips with the MTD/NVMEM-style driver stack through board-specific chip descriptions.

## Risks
Incorrect `byte_len`, `page_size`, or address flags can wrap writes, address the wrong cells, or expose writes on read-only hardware. The fixed `name[10]` must be bounded.

## Test/build signals
Build signals are platform data users compiling. Runtime signals include correct capacity reporting, page-aligned writes, and expected read-only enforcement.
