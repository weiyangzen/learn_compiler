# Research: sources/linux/drivers/media/tuners/si2157_priv.h

## Purpose
Defines private state, command layout, chip identifiers, capability macros, pad IDs, and firmware filenames for the Si2157-family driver. It is the implementation contract shared inside the Si2157 module.

## Important APIs/Data Structures
`enum si2157_pads` names optional media-controller pads. `struct si2157_dev` holds mutex-protected I2C state, frontend pointer, active/config flags, chip part ID, IF port/frequency, tuned frequency/bandwidth, delayed RSSI work, and optional media entity/pads. `enum si2157_part_id` enumerates supported Silicon Labs parts. `struct si2157_tuner_info` maps a part and ROM to firmware metadata. `struct si2157_cmd` is the generic command buffer with `args`, `wlen`, and `rlen`. `SUPPORTS_1700KHz()` and `SUPPORTS_ATV_IF()` encode part-specific capabilities.

## Control Flow
The header itself has no control flow, but its definitions drive the main driver's behavior. `si2157_cmd` instances are populated before every firmware command. `si2157_dev.active` gates set-params calls. Capability macros decide bandwidth selection and analog support. Firmware constants are used by the ROM detection table and module firmware declarations.

## Dependencies
Includes Linux firmware APIs, V4L2 media-controller helpers, and the public `si2157.h`. It depends on `CONFIG_MEDIA_CONTROLLER` for media entity fields.

## Integration Points
Only `si2157.c` should consume these private definitions. The public integration boundary remains `si2157_config`; this file holds internals that must remain synchronized with the command protocol and firmware naming.

## Risks
Incorrect firmware filenames or part capability macros directly affect initialization and tuning behavior. The command buffer length `SI2157_ARGLEN` must remain large enough for all protocol commands. Media pad definitions must match entity setup in the implementation.

## Test/Build Signals
Build failures would appear if firmware constants, pad names, or private state fields fall out of sync with `si2157.c`. Runtime signals include successful firmware selection, analog-capability checks, and media entity registration.
