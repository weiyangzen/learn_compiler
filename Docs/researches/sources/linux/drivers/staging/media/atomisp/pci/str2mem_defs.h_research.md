# Research: sources/linux/drivers/staging/media/atomisp/pci/str2mem_defs.h

## Purpose
This header defines register bit masks, command encodings, and register indexes for the AtomISP stream-to-memory hardware block.

## Important APIs/Data Structures
The file provides command/control masks such as `_STR2MEM_CRUN_BIT`, `_STR2MEM_CMD_BITS`, `_STR2MEM_COUNT_BITS`, command values for blocks, packets, bytes, and bytes-from-packet, register IDs for reset, endianness, bit swapping, sync levels, read-post-write sync, dual-byte input, status update, and `_STR2MEM_REG_ALIGN`.

## Control Flow
No executable flow exists. Low-level hardware accessors use these constants to compose register values and address register slots.

## Dependencies
The header has no includes; it is pure preprocessor hardware definition.

## Integration Points
It integrates with stream-to-memory device code that programs capture or input-system data movement in AtomISP.

## Risks
These constants are hardware ABI values. Incorrect bit definitions can corrupt stream capture, endianness, or synchronization. Lack of types means misuse is caught only by runtime behavior or higher-level validation.

## Test and Build Signals
Build signals are successful macro use in hardware-access code. Runtime signals include correct stream-to-memory transfer counts, no synchronization stalls, and expected reset/endianness behavior.
