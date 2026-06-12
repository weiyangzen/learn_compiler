# Research: sources/linux/sound/usb/6fire/comm.h

## Purpose
Defines the 6Fire communication runtime interface used by MIDI and control modules.

## Important APIs/data structures
Declares `COMM_RECEIVER_BUFSIZE`, `struct comm_runtime`, and lifecycle functions `usb6fire_comm_init`, `usb6fire_comm_abort`, and `usb6fire_comm_destroy`. The runtime contains the receiver URB, receiver buffer, serial byte, and command/URB helper callbacks.

## Control flow
No implementation flow. It specifies that communication init installs callbacks and that other modules call through the runtime rather than constructing protocol messages directly.

## Dependencies
Includes `common.h` for USB/ALSA types and forward declarations.

## Integration points
`control.c` calls `write8/write16`; `midi.c` calls `init_urb`; `chip.c` owns lifecycle. The header is the contract for those cross-file calls.

## Risks
The `write16` prototype names `vh, vl`, while implementation and call sites pass low/high values according to the device protocol; changes must preserve actual byte order. Function pointers can be null only before successful init.

## Test/build signals
Build signal is type compatibility across `comm.c`, `control.c`, and `midi.c`. Runtime signal is all users seeing a non-null `chip->comm` before issuing commands.
