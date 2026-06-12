# Research: sources/linux/drivers/staging/media/atomisp/pci/input_system_ctrl_defs.h

## Purpose
This header defines the register map, reset values, field widths, command/ack token IDs, and bit-field positions for the input-system controller.

## Important APIs/Data Structures
Macros cover 23 controller registers, capture/acquisition memory-region setup, command and acknowledge registers, FSM status registers, reset defaults, field widths, token IDs such as capture frames, frame extension, acquisition frame, override on/off, and device-error acknowledgement, plus port IDs and no-ack constants.

## Control Flow
There is no code. Controller programming uses these constants to configure memory regions, write next commands, poll acknowledgements, and inspect FSM state.

## Dependencies
The file is self-contained hardware metadata.

## Integration Points
Input-system control paths use this map to coordinate capture units A/B/C, acquisition, DMA capture units, and SP/host command handshakes.

## Risks
Token and bit-position mistakes can deadlock command/ack handshakes or send commands to the wrong capture/acquisition port. Reset values of `15` mark invalid command/ack after reset, so treating them as valid tokens would hide reset state.

## Test/Build Signals
Build checks macro references. Runtime signals include successful capture unit initialization, command acknowledgements, and stable FSM status during sensor streaming.
