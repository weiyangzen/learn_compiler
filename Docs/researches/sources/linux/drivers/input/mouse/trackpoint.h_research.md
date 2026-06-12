# Research: sources/linux/drivers/input/mouse/trackpoint.h

## Purpose

This header defines TrackPoint PS/2 command constants, variant identifiers, tunable register addresses, bit masks, power-on defaults, the per-device state structure, and the public detection prototype.

## Important APIs/Data Structures

- Variant IDs identify IBM, ALPS, Elan, NXP, JYT Synaptics, and Synaptics TrackPoint-compatible devices.
- Command constants include `TP_COMMAND`, `TP_READ_ID`, `TP_POR`, register read/write/toggle operations, external device control, and mode manipulation commands.
- Register constants and masks describe sensitivity, speed, inertia, reach, drag thresholds, press-to-select, skipback, external-device disable, source tagging, and double-tap behavior.
- `MAKE_PS2_CMD()` builds encoded libps2 command descriptors from parameter count, result count, and command byte.
- `struct trackpoint_data` stores the runtime variant/firmware plus cached tunable values used by `trackpoint.c`.

## Control Flow

- The header has no executable control flow.
- Runtime flow in `trackpoint.c` is directed by command/register constants for detection, reset, sysfs reads/writes, synchronization, and double-tap enabling.
- Default constants determine which values are skipped after a successful power-on reset.

## Dependencies

- Assumes psmouse/libps2 consumers can provide `struct psmouse` and the PS/2 command interface.
- The declared `trackpoint_detect()` must be linked from `trackpoint.c`.
- The comments reference IBM TrackPoint engineering documentation as the source for command/register meanings.

## Integration Points

- Included by `trackpoint.c` and any psmouse protocol code that calls `trackpoint_detect()`.
- Constants map directly to sysfs attributes exposed by `trackpoint.c`.
- `struct trackpoint_data` is the private state contract between setup, reconnect, disconnect, and attribute handlers.

## Risks

- Incorrect default values or masks can cause `trackpoint_sync()` to skip required writes or toggle the wrong feature.
- Register constants overlap in places, so semantic naming must be interpreted with the command/mask pair, not address alone.
- Extending the struct or constants requires matching updates in `trackpoint.c` macros and visibility rules.

## Test/Build Signals

- Build signal: `trackpoint.c` compiles with all command, mask, and default references resolved.
- Runtime signal: known TrackPoint variants are accepted and sysfs attributes map to expected hardware settings.
- Regression signal: wrong defaults typically show as changed pointer speed, disabled middle button behavior, or lost press-to-select after reconnect.
