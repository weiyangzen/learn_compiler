# Research: sources/linux/drivers/staging/media/atomisp/pci/isp_capture_defs.h

## Purpose
Defines capture-unit register layout, token formats, MIPI packet constants, and capture FSM states.

## Important APIs/Data Structures
Macros include capture register IDs/widths/reset values, init/start/stop bitfields, command tokens (`START`, `STOP`, `FREEZE`, `RESUME`, `INIT`), acknowledgement tokens, packet field positions, MIPI data type codes, and states such as `CAPT_FREE_RUN`, `CAPT_FREEZE`, and `CAPT_RUN`.

## Control Flow
No executable flow. Constants are used by hardware command encoders and status decoders.

## Dependencies
No external includes; this is a pure definitions header.

## Integration Points
Included by ISP2400 input-system local configuration and capture-unit control code.

## Risks
Capture token and register bitfield values must match hardware. Several constants mirror acquisition definitions with different prefixes, which creates drift risk.

## Test/Build Signals
Build catches consumers that reference renamed macros. Hardware tests should exercise start/stop/freeze/resume, packet length reporting, and FSM state decoding.
