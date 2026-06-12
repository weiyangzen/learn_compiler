# Research: sources/linux/include/uapi/linux/ultrasound.h

## Purpose
This header exports legacy OSS sequencer macros for controlling Gravis Ultrasound synthesizer voices through private sequencer events.

## Important APIs/Data Structures
Command constants such as `_GUS_VOICEON`, `_GUS_VOICEOFF`, `_GUS_VOICEFREQ`, `_GUS_VOICEVOL`, and `_GUS_RAMPRATE` identify private GUS operations. `_GUS_CMD` writes an eight-byte `SEQ_PRIVATE` event into the sequencer buffer. Public macros like `GUS_VOICEON`, `GUS_VOICEFREQ`, and `GUS_VOLUME_SCALE` wrap `_GUS_CMD`.

## Control Flow
Userspace code using OSS sequencer macros queues an eight-byte private event. The target sequencer/synth driver interprets channel, voice, command, and two 16-bit parameters.

## Dependencies
The macros assume OSS sequencer symbols such as `SEQ_PRIVATE`, `_SEQ_NEEDBUF`, `_SEQ_ADVBUF`, `_seqbuf`, and `_seqbufptr` exist in the including context.

## Integration Points
It integrates legacy music applications with the OSS Gravis Ultrasound driver interface.

## Risks
The macros write directly into global sequencer buffers and cast bytes to `unsigned short *`, so they depend on the including environment and historical alignment assumptions.

## Test/Build Signals
Build signals require inclusion with the OSS sequencer macro environment. Runtime signals are correctly formed private events and audible or inspectable GUS voice changes on supported legacy setups.
