# Research: sources/linux/sound/usb/6fire/common.h

## Purpose
Provides common includes, prefix, and forward declarations for the 6Fire driver.

## Important APIs/data structures
Defines `PREFIX "6fire: "` and forward-declares `struct sfire_chip`, `midi_runtime`, `pcm_runtime`, `control_runtime`, and `comm_runtime`.

## Control flow
No executable flow. It reduces include coupling between 6fire headers.

## Dependencies
Includes Linux slab and USB headers plus ALSA core definitions.

## Integration points
All local 6fire headers include this file, making it the shared type-declaration base for the driver.

## Risks
Adding full structure definitions here would increase coupling. Removing included core headers can break dependent headers that currently rely on inherited type definitions.

## Test/build signals
Build signal is successful compilation of all 6fire headers and sources with no incomplete-type or missing include errors.
