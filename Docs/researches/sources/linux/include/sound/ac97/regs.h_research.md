# Research: sources/linux/include/sound/ac97/regs.h

## Purpose
This header is the central AC97 register and bit-field catalog. It names standard codec registers, slot assignments, capability bits, power states, extended audio/modem fields, S/PDIF fields, and paging/interrupt bits used by AC97 codec and controller code.

## Important APIs/Data Structures
The file provides constants rather than functions or structs. Important groups include register offsets such as `AC97_RESET`, `AC97_MASTER`, `AC97_EXTENDED_ID`, `AC97_EXTENDED_STATUS`, `AC97_SPDIF`, modem registers, vendor ID registers, and AC97 2.3 page-one registers. It defines mute masks, AC-Link slot IDs, base capability masks, general-purpose double-rate slot selection, powerdown bits, extended audio ID/status bits, S/PDIF control bits, interrupt/paging flags, and modem status bits.

## Control Flow
There is no executable control flow. Runtime code uses these constants to read capability registers after reset, decide which optional paths are available, program power and sample-rate behavior, select AC-Link slots, and interpret S/PDIF or modem status.

## Dependencies
The header is self-contained and has no includes. It is included by higher-level AC97 headers, notably `sound/ac97_codec.h`, and by AC97 bus or codec implementations that need symbolic register access.

## Integration Points
`sound/ac97_codec.h` builds legacy ALSA AC97 codec state around these offsets and bit masks. Controller callbacks in `sound/ac97/controller.h` receive register numbers that should normally be values from this file. PCM slot allocation, power management, modem support, and S/PDIF control construction all depend on the register semantics defined here.

## Risks
These constants encode hardware ABI values, so accidental renumbering or mask changes would break real codec programming. Some registers are optional or revision-specific; code must check advertised capability bits before using them. Several slots have overlapping aliases depending on direction, double-rate mode, or S/PDIF use, so slot allocation code must interpret aliases in context.

## Test/Build Signals
Build signals are broad because many AC97 users include this file. Runtime signals include correct AC97 probe IDs, mixer controls matching codec capabilities, successful power-state transitions, valid sample-rate programming, and S/PDIF status reporting that matches the connected stream.

