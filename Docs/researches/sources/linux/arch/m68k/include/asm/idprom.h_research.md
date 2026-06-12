# Research: sources/linux/arch/m68k/include/asm/idprom.h

## Purpose
Defines the Sun-style IDPROM layout used by m68k Sun3 systems for machine identification, Ethernet MAC address discovery, and serial metadata.

## Important APIs/Data Structures
- `struct idprom` stores format, machine type, MAC address, manufacture date, 24-bit serial number, checksum, and reserved bytes.
- Exports `idprom`, `idprom_init()`, and `SUN3_IDPROM_BASE`.

## Control Flow
- Consumers call `idprom_init()` early, then read fields from the global `idprom` pointer to derive platform identity and network defaults.

## Dependencies
- Includes `linux/types.h` and assumes Sun3 control-space mapping for `SUN3_IDPROM_BASE`.

## Integration Points
- Ties into Sun3 platform detection, machine tables, and network driver setup that needs a built-in Ethernet address.

## Risks
- Bitfield use for the 24-bit serial number is ABI-sensitive and depends on expected endianness/layout.
- A bad checksum or wrong mapping would poison multiple downstream subsystems because this structure carries core identity data.

## Test/Build Signals
- Build signal is clean use of the structure by Sun3 code.
- Runtime checks should confirm checksum validation, correct `id_machtype`, and stable MAC extraction from real or emulated IDPROM contents.
