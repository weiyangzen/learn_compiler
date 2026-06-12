# Research: sources/linux/sound/firewire/lib.h

## Purpose

Declares shared FireWire audio helper flags and the synchronous transaction API.

## Important APIs and Data Structures

Defines `FW_GENERATION_MASK`, `FW_FIXED_GENERATION`, `FW_QUIET`, `snd_fw_transaction()`, and inline `rcode_is_permanent_error()`.

## Control Flow

The header itself has no runtime flow. Callers pass transaction code, offset, buffer, length, and flags to the implementation in `lib.c`.

## Dependencies

Depends on FireWire constants, kernel types/scheduling includes, and ALSA rawmidi include context.

## Integration Points

This is the common helper interface used by Digi00x, Fireface, Fireworks, FCP, iSight, and other FireWire audio code.

## Risks

Flag bits must not collide with generation bits. Permanent error classification affects retry logic in all users.

## Test and Build Signals

Build signals are all helper callers compiling and linking against `snd_fw_transaction()` and inline rcode classification.
