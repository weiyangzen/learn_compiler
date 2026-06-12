# Research: sources/linux/include/linux/rtsx_usb.h

## Purpose
This header defines the Realtek RTS5139 USB card-reader controller interface, including USB endpoint/request constants, controller state, command protocol offsets, register maps, and helper functions.

## Important APIs/Data Structures
`struct rtsx_ucr` stores USB IDs, package/chip version, clock, command/response buffers, USB device/interface pointers, current SG request, timer, and device mutex. APIs include card-status, register read/write over bulk or EP0, command batching/sending, response retrieval, data transfer, ping-pong buffer read/write, clock switching, and card-exclusive checks. Inline helpers initialize command headers, toggle LEDs, and clear FSM/DMA errors.

## Control Flow
Callers initialize a command buffer with the `RTCR` header, append register commands, send the command over USB, and read a response. Data transfers use USB pipes and optional scatter-gather. EP0 helpers provide direct control-register access for simple operations such as LEDs and error clearing.

## Dependencies
The header depends on `linux/usb.h`, USB SG requests, timers, mutexes, and Realtek protocol constants. It defines extensive SD/MS controller register and bit fields locally.

## Integration Points
The RTSX USB core and child SD/MS drivers use this interface to control card power, clocks, card detect, transfer modes, and hardware error recovery. It mirrors many concepts from the PCI header but uses USB transport primitives.

## Risks
Command buffer offsets and lengths are fixed protocol details; overruns or wrong stage flags will desynchronize device responses. The local snapshot contains repeated macro definitions, including duplicate card-share and sampling-delay macros, and the final include-guard comment names `__RTS51139_H` rather than the actual guard. These are review/build hygiene signals.

## Test/Build Signals
Build RTSX USB core plus SD/MMC and MemoryStick child modules. Runtime coverage should include EP0 register access, batched commands, response timeout handling, SG and non-SG transfer, LED helpers, card detect, clock switching, and FSM/DMA error clearing.
