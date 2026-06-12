# Research: sources/linux/lib/crc/crc-ccitt.c

## Purpose
Implements the reflected CRC-CCITT table and update function for kernel users of `<linux/crc-ccitt.h>`.

## Important APIs/Data Structures
Exports `crc_ccitt_table[256]` and `crc_ccitt()`. The byte-level update is delegated to the header inline `crc_ccitt_byte()` using the exported table.

## Control Flow
`crc_ccitt()` iterates over every input byte, updates the running 16-bit CRC through the table-backed byte helper, and returns the final CRC without applying hidden seed or final XOR policy.

## Dependencies
Depends on `linux/crc-ccitt.h`, exported symbols, module metadata, and fixed polynomial table data for the reflected 0x8408 representation of CRC-CCITT.

## Integration Points
Used by drivers and protocols that select `CONFIG_CRC_CCITT` and call the common CRC-CCITT API. The table is exported for callers that need byte-at-a-time inline updates.

## Risks
Correctness relies on the table matching the reflected polynomial convention expected by the header helper. Callers are responsible for seed and finalization conventions, so mixing CCITT variants can produce plausible but wrong values.

## Test/Build Signals
Signals include successful `crc-ccitt.o` build and external users resolving `crc_ccitt()` or `crc_ccitt_table`; known-vector tests should confirm the desired CCITT variant and seed policy.
