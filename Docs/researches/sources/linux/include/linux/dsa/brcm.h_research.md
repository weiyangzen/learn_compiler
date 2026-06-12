# Research: sources/linux/include/linux/dsa/brcm.h

## Purpose
This header defines compact Broadcom DSA tag helper macros for combining and extracting port and queue values.

## Important APIs/data structures
- `BRCM_TAG_SET_PORT_QUEUE(p, q)` packs a port and queue into one value.
- `BRCM_TAG_GET_PORT(v)` extracts the port.
- `BRCM_TAG_GET_QUEUE(v)` extracts the low-byte queue.

## Control flow
Transmit paths pack port/queue metadata before building Broadcom tags, and receive/control paths decode the combined value. The macros are pure arithmetic and have no branches.

## Dependencies
The file is self-contained.

## Integration points
It integrates Broadcom DSA tagger code with switch metadata encoding for port and queue selection.

## Risks
The macros do not mask the port input and only mask the queue on extraction, so callers must supply values in the expected range. Wider values can overlap fields.

## Test/build signals
Build coverage comes from Broadcom tagger users. Runtime signals include packets egressing the intended port/queue and decoded metadata matching encoded values.
