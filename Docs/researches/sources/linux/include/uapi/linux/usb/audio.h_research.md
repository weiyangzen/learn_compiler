# Research: sources/linux/include/uapi/linux/usb/audio.h

## Purpose
This header exports USB Audio Class descriptor, request, terminal, control, and helper definitions for audio, audio streaming, and MIDI streaming interfaces.

## Important APIs/Data Structures
Constants cover UAC versions, subclasses, descriptor subtypes, control requests, terminal types, feature-unit controls, processing controls, MIDI jack types, audio formats, endpoint attributes, and status bits. Structures model UAC1 audio-control headers, input/output terminals, mixer, selector, feature, processing and extension units, audio-streaming headers, format descriptors, isochronous endpoints, and status words. Several declaration macros and inline accessors handle variable-length descriptors.

## Control Flow
USB audio code parses standard USB descriptors, uses subtype constants to dispatch to the matching descriptor layout, and uses class-specific control request IDs to get or set unit controls. Inline helpers compute offsets inside variable-length descriptors.

## Dependencies
It depends on Linux fixed-width types and standard USB descriptor conventions supplied by related USB headers.

## Integration Points
It integrates USB audio gadget or host drivers, ALSA USB audio parsing, and descriptor generation code.

## Risks
Many layouts are variable length. Incorrect channel counts, source counts, or version assumptions can make helper offsets point at the wrong fields.

## Test/Build Signals
Build signals include compiling descriptor parsers/generators and checking packed layout sizes. Runtime signals include successful enumeration of UAC devices, correct mixer/control discovery, and valid class-specific control transfers.
