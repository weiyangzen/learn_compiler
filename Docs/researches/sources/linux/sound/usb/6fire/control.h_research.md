# Research: sources/linux/sound/usb/6fire/control.h

## Purpose
Declares 6Fire mixer/control runtime state and the callbacks used by PCM to program the device.

## Important APIs/data structures
Defines rate enum values from 44.1 kHz through 192 kHz, `CONTROL_MAX_ELEMENTS`, and `struct control_runtime` with callback pointers, route switches, streaming flags, output volumes/mute bits, input volumes, and update masks.

## Control flow
No implementation flow. The header describes the state machine surface consumed by `pcm.c` and implemented by `control.c`.

## Dependencies
Includes `common.h` for shared USB/ALSA type context.

## Integration points
`chip.c` manages lifecycle; `pcm.c` calls the function pointers; ALSA controls in `control.c` mutate the state fields and update hardware.

## Risks
Arrays are fixed to six output and two input channels, matching the current driver assumptions. Rate enum ordering must remain synchronized with PCM packet-size/rate tables and firmware endpoint max-packet data.

## Test/build signals
Build signal is enum/table compatibility across `control.c`, `pcm.c`, and `firmware.c`. Runtime signal is correct hardware setup at all six supported rates.
