# Research: sources/linux/drivers/staging/media/atomisp/pci/input_switch_2400_defs.h

## Purpose
This header defines ISP2400 input switch LUT addressing helpers and routing selection values.

## Important APIs/Data Structures
`_HIVE_INPUT_SWITCH_GET_LUT_REG_ID(ch_id, fmt_type)` and `_HIVE_INPUT_SWITCH_GET_LUT_REG_LSB(fmt_type)` compute packed LUT register and bit offset. Selection macros route to no output, primary formatter, secondary formatter, or stream-to-memory.

## Control Flow
The macros are used during input routing setup to pack format/channel routes into LUT registers.

## Dependencies
It is self-contained and specific to the 2400 input switch layout.

## Integration Points
Input formatter subsystem setup uses these definitions when routing CSI virtual channels and MIPI data types to formatter or memory paths.

## Risks
The register packing assumes two bits per format and two LUT registers per channel. Using it for a non-2400 input switch or a format namespace beyond the expected range will misroute input.

## Test/Build Signals
Build validates macro expansion. Runtime validation includes correct routing of primary, secondary, and stream-to-memory input paths on ISP2400.
