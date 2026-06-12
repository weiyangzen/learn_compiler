# Research: sources/linux/include/sound/asoundef.h

## Purpose
This header collects ALSA symbolic constants for digital audio interface metadata and MIDI. It defines IEC958/AES subframe and channel-status bit masks, CEA-861 audio infoframe fields, MIDI command bytes, and MIDI controller numbers.

## Important APIs/Data Structures
The file is constant-only. IEC958 groups include subframe preamble/sample/validity/user/channel/parity masks and AES professional/consumer status bytes for emphasis, sample frequency, category, word length, original frequency, clock accuracy, and copy-management fields. CEA-861 constants describe HDMI/DisplayPort audio infoframe coding type, channel count, sample frequency, sample size, downmix inhibit, and level shift. MIDI constants define channel count, drum channel, command/status bytes, and controller IDs.

## Control Flow
There is no executable flow. Drivers and helpers use these masks to construct or decode IEC958 channel-status bytes, HDMI/DP audio infoframes, and MIDI messages.

## Dependencies
The header is self-contained and has no includes. It assumes callers use appropriately sized integer fields for bit masks and byte values.

## Integration Points
IEC958 constants are used by S/PDIF receivers/transmitters, PCM IEC958 helpers, HDMI/DP audio paths, and ALSA controls exposing channel status. MIDI constants integrate with raw MIDI, sequencer, and MIDI emulation code.

## Risks
These values encode external protocol ABIs. Misusing professional versus consumer AES fields can advertise wrong sample rates or copy state. Some fields use overlapping bit positions with context-dependent meanings, so code must choose masks based on the channel-status byte and mode.

## Test/Build Signals
Build signals are broad include coverage. Runtime signals include correct IEC958 status bytes for PCM/non-PCM streams, HDMI/DP infoframes accepted by sinks, and MIDI parser/emitter behavior matching standard command and controller numbers.

