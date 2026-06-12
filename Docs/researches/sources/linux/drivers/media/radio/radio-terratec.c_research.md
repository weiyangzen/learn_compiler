# Research: sources/linux/drivers/media/radio/radio-terratec.c

## Purpose
`radio-terratec.c` supports the TerraTec ActiveRadio standalone ISA card through the shared `radio-isa` framework.

## Important APIs/Data Structures
The file allocates plain `struct radio_isa_card` instances and registers `terratec_ops` for mute/volume, frequency setting, and signal detection. A single default I/O module parameter is set to `0x590`, with `radio_nr` controlling the V4L2 node number.

## Control Flow
Module init registers one ISA device with the common framework. Volume writes duplicate the volume value for both channels and clock eight bits through `io + 1`. Frequency programming converts V4L2 low-unit frequency to an internal value with a 10.7 MHz IF offset, expands it into a 25-bit buffer, and clocks those bits through write-enable/data/clock bits at the base port.

## Dependencies
The driver depends on the `radio-isa` helper, ISA port I/O, V4L2 headers, and module/region infrastructure.

## Integration Points
`radio-isa` handles V4L2 registration, common controls, probing, and removal. This file supplies the TerraTec-specific port list, region size, card name, maximum volume, stereo capability, and hardware callbacks.

## Risks
The comments note only one known port and limited hardware verification. The frequency programming algorithm is historical and weakly documented. Signal strength is binary and inverted from a single input bit.

## Test/Build Signals
Build requires the radio ISA framework. Runtime validation includes region claim at `0x590`, radio node registration, volume changes on both channels, successful tune across FM range, signal bit reporting, and clean unregister on module exit.
