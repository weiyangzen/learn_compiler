# Research: sources/linux/sound/firewire/bebob/bebob_focusrite.c

## Purpose
This file supplies Focusrite Saffire-family BeBoB model specifications, including custom clock/rate registers and metering layouts.

## Important APIs/Data Structures
It defines Focusrite register offsets under `SAFFIRE_ADDRESS_BASE`, endian-safe register access helpers, clock source maps for Saffire Pro 10/26, rate conversion through `rates[]`, meter labels, and exported specs `saffirepro_26_spec`, `saffirepro_10_spec`, `saffire_le_spec`, and `saffire_spec`.

## Control Flow
Saffire Pro rate get/set reads or writes the no-reboot rate register. Clock get reads the clock-source register and maps hardware values to driver indices. Meter get reads a register block and applies Saffire LE channel reordering when needed.

## Dependencies
The file depends on BeBoB shared types, FireWire transactions, ALSA control/meter consumers via `snd_bebob_spec`, and generic BeBoB stream rate functions for non-Pro models.

## Integration Points
The main BeBoB probe table selects these specs for Focusrite IDs. `bebob_stream_get_clock_src()`, PCM open constraints, and proc meter/clock readers consume the callbacks.

## Risks
Clock maps differ between Pro 10 and Pro 26; using the wrong `types` array changes interpretation. Meter byte order and LE-specific swaps are hardware-specific and fragile. Unsupported register values return `-EIO`.

## Test/Build Signals
Build requires exported spec symbols. Runtime signals include correct Saffire clock source, rate changes through the custom register, and sensible `/proc/asound/.../firewire/meter` output where metering exists.
