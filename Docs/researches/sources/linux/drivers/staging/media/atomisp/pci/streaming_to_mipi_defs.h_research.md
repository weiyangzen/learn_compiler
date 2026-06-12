# Research: sources/linux/drivers/staging/media/atomisp/pci/streaming_to_mipi_defs.h

## Purpose
This header defines bit positions used to pack streaming control and data into a MIPI-like word format inside AtomISP support code.

## Important APIs/Data Structures
It defines bit positions for valid flags, start/end of line, start/end of frame, channel ID LSB, and data A LSB: `HIVE_STR_TO_MIPI_VALID_A_BIT`, `VALID_B_BIT`, `SOL_BIT`, `EOL_BIT`, `SOF_BIT`, `EOF_BIT`, `CH_ID_LSB`, and `DATA_A_LSB`.

## Control Flow
There is no executable flow. Packing/unpacking code uses these macros to build or decode stream words.

## Dependencies
The file has no includes and provides only hardware/format constants.

## Integration Points
It is part of the AtomISP input-system support layer where streaming test/generator paths are converted toward MIPI receiver semantics.

## Risks
Bit position drift would make stream markers or channel IDs unreadable to downstream hardware/firmware. `DATA_A_LSB` is derived from `VALID_B_BIT + 1`, so changing control-bit layout requires coordinated updates.

## Test and Build Signals
Build signals are macro resolution in stream packing code. Runtime signals include correct SOF/EOF/SOL/EOL detection and valid channel routing for streaming-to-MIPI paths.
