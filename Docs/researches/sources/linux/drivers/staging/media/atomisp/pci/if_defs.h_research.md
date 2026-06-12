# Research: sources/linux/drivers/staging/media/atomisp/pci/if_defs.h

## Purpose
This header defines input formatter request command constants for frame, line, and vector requests.

## Important APIs/Data Structures
The constants are `HIVE_IF_FRAME_REQUEST`, `HIVE_IF_LINES_REQUEST`, and `HIVE_IF_VECTORS_REQUEST`, with encoded values `0xA000`, `0xB000`, and `0xC000`.

## Control Flow
There is no executable flow. Firmware or host-side input-formatter control paths use these values when building request words.

## Dependencies
The file has no external includes.

## Integration Points
Input formatter and SP/ISP control code consumes these command tags when requesting image data at different granularities.

## Risks
These values are hardware/firmware contracts. Changing them breaks command decoding between host, SP, and input formatter logic.

## Test/Build Signals
Build impact is limited to macro visibility. Runtime validation is successful input formatter data requests during sensor and FIFO input modes.
