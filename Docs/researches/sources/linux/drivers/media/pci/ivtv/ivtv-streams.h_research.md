# Research: sources/linux/drivers/media/pci/ivtv/ivtv-streams.h

## Purpose
Declares ivtv stream lifecycle and capture/decode control functions for use outside `ivtv-streams.c`.

## Important APIs/Data Structures
Prototypes cover stream setup/register/cleanup, encoder start/stop, decoder start/stop, stopping all captures, and passthrough mode. They operate on `struct ivtv` and `struct ivtv_stream`.

## Control Flow
The header contains no flow, but its API groups stream management into device lifecycle functions and active capture/decode functions.

## Dependencies
Depends on declarations of `struct ivtv`, `struct ivtv_stream`, and standard integer types from surrounding includes.

## Integration Points
Used by driver init/remove, ioctl command handlers, file operations, and module paths that need to force stream shutdown.

## Risks
The functions assume serialization and stream ownership checks are handled by callers where appropriate. Stop functions can affect firmware and IRQ state shared by other streams.

## Test/Build Signals
Compile and link checks ensure all stream control users match the implementation. Runtime validation should cover setup failure unwind, node registration, and balanced start/stop calls.
