# Research: sources/linux/lib/crc/crc16.c

## Purpose
Implements the classic reflected CRC-16 table update routine for kernel users.

## Important APIs/Data Structures
Defines a private `crc16_table[256]` for polynomial 0x8005 and exports `crc16()`.

## Control Flow
`crc16()` iterates over input bytes, indexes the table by the low CRC byte XOR the input byte, shifts the CRC right, and returns the updated 16-bit value.

## Dependencies
Depends on `linux/crc16.h`, module/export infrastructure, and fixed lookup-table data.

## Integration Points
Selected by `CONFIG_CRC16` and used by kernel code needing the common reflected CRC-16 algorithm. It is also part of the CRC KUnit test matrix.

## Risks
Callers must pass the correct initial value for their protocol variant. This implementation is byte-at-a-time and generic; large-volume users might prefer specialized algorithms if available elsewhere.

## Test/Build Signals
Signals include successful `crc16.o` build, exported `crc16()` resolution, and KUnit CRC16 tests comparing against the bitwise reference.
