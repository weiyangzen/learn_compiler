# Research: sources/linux/include/dt-bindings/mfd/arizona.h

## Purpose
Provides device-tree constants for Cirrus/Wolfson Arizona audio-codec MFD GPIO and accessory-detection configuration.

## Important APIs/Data Structures
Definitions cover GPIO alternate functions (`ARIZONA_GP_FN_*`), GPIO configuration bits (`ARIZONA_GPN_*`), common composed GPIO modes (`ARIZONA_GP_DEFAULT`, input, output), 32 kHz clock source selection, digital microphone supplies, input modes, microphone-detect timing, accessory-detect modes, and GPSW switch states.

## Control Flow
No code executes here. DTS properties use these symbolic values; the Arizona MFD, GPIO, regulator, and codec child drivers parse the resulting integer cells and program codec registers accordingly.

## Dependencies
The header is self-contained and mirrors Arizona register encodings exposed through binding properties.

## Integration Points
Integrated by board device trees for Arizona-family codecs where GPIO pins, mic detection, DMIC routing, and accessory modes must be described declaratively.

## Risks
Several constants are bitfields while others are plain enumerations. Mixing function IDs with `ARIZONA_GPN_*` flags is intentional for GPIO configuration, but applying those bits to non-GPIO properties can silently produce invalid register values.

## Test/Build Signals
Build signals are dtc preprocessing and schema validation for Arizona bindings. Runtime signals include correct codec GPIO direction/function, stable mic/accessory detection, and expected 32 kHz/DMIC source behavior.
