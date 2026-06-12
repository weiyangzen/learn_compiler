# Research: sources/linux/lib/crc/crc-itu-t.c

## Purpose
Implements CRC ITU-T V.41 using a static 0x1021 table and a simple exported update routine.

## Important APIs/Data Structures
Exports `crc_itu_t_table[256]` and `crc_itu_t()`. The table supports the header byte helper `crc_itu_t_byte()`.

## Control Flow
`crc_itu_t()` walks the buffer byte by byte, applies the table-backed ITU-T update using the supplied previous CRC, and returns the updated 16-bit value.

## Dependencies
Depends on `linux/crc-itu-t.h`, export/module infrastructure, and the fixed big-endian 0x1021 polynomial table.

## Integration Points
Enabled by `CONFIG_CRC_ITU_T` for modules that include `<linux/crc-itu-t.h>`. The exported table lets inline users share the same lookup data.

## Risks
The implementation does not encode a canonical initial value or final XOR; users must supply variant-specific seeds. Table corruption or endian convention confusion would affect all inline and function users.

## Test/Build Signals
Signals include `crc-itu-t.o` being selected by Kconfig and callers resolving the exported function/table; known-vector CRC V.41 checks are the primary behavioral signal.
