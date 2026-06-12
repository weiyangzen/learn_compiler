# Research: sources/linux/drivers/staging/media/atomisp/pci/isp_acquisition_defs.h

## Purpose
Defines acquisition-unit register IDs, widths, reset values, token formats, and MIPI packet/data-type constants.

## Important APIs/Data Structures
Macros cover acquisition register alignment, FSM state widths, register IDs such as `ACQ_START_ADDR_REG_ID`, command/ack token IDs, bitfield indexes, packet info values, and MIPI data type values for YUV, RGB, RAW, embedded, short, and user-defined packets.

## Control Flow
No executable flow. The macros are used to encode/decode hardware commands, acknowledgements, and packet headers.

## Dependencies
No includes beyond the guard; all content is preprocessor constants.

## Integration Points
Included by ISP2400 input-system local definitions and acquisition-unit programming code.

## Risks
Token bit indexes and widths are hardware ABI. Inconsistent constants between acquisition and capture paths can break packet accounting or memory-region selection.

## Test/Build Signals
Compile catches duplicate/missing macro usage only indirectly. Hardware tests should validate command token generation and packet type decoding.
