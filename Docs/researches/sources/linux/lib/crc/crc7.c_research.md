# Research: sources/linux/lib/crc/crc7.c

## Purpose
Implements the big-endian CRC7 update routine used by small storage/protocol formats.

## Important APIs/Data Structures
Defines private `crc7_be_syndrome_table[256]` and exports `crc7_be()`.

## Control Flow
`crc7_be()` treats the CRC as left-aligned in a byte, XORs each input byte with the current CRC, and looks up the next syndrome table entry.

## Dependencies
Depends on `linux/crc7.h`, fixed polynomial table data for x^7 + x^3 + 1, and module/export infrastructure.

## Integration Points
Selected by `CONFIG_CRC7`; used by callers that need the left-aligned CRC7 representation returned by the common header contract.

## Risks
The low bit of the returned byte is not part of the CRC. Callers expecting a packed 7-bit numeric value must not reinterpret the representation without shifting.

## Test/Build Signals
Signals include `crc7.o` selection and KUnit CRC7 BE tests passing against the reference implementation.
