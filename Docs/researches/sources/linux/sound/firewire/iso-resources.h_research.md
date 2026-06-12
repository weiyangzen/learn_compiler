# Research: sources/linux/sound/firewire/iso-resources.h

## Purpose

Declares the shared FireWire isochronous resource manager interface and state structure.

## Important APIs and Data Structures

`struct fw_iso_resources` contains a public `channels_mask` plus private unit, mutex, selected channel, bandwidth, overhead, generation, and allocated flag. It declares init/destroy/allocate/update/free functions.

## Control Flow

The header has no runtime flow; callers initialize a resource object, optionally adjust `channels_mask`, allocate before streaming, update after bus reset, free after streaming, and destroy during cleanup.

## Dependencies

Depends on Linux mutex/types headers and a forward declaration of `struct fw_unit`.

## Integration Points

Provides the common compile-time contract used by FireWire audio stream managers and standalone drivers.

## Risks

Callers can see struct fields despite comments marking most private; misuse of `allocated`, `generation`, or `channel` can break resource accounting. `channels_mask` must be set before allocation.

## Test and Build Signals

Build signals are consistent declarations with `iso-resources.c`; runtime signals are drivers using the lifecycle without warnings.
