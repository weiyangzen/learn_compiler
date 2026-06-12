# Research: sources/linux/drivers/input/tablet/wacom_serial4.c

## Purpose
This file implements a serio protocol driver for Wacom protocol 4 serial tablets. It negotiates model/configuration information over RS232-style serio, configures the tablet, parses 7-byte binary packets, and reports stylus, eraser, cursor, pressure, and wheel events.

## Important APIs/Data Structures
`struct wacom` stores the input device, command completion, expected response byte, model flags, coordinate/resolution limits, active tool, packet index, data buffer, and physical path. Important functions include `wacom_connect`, `wacom_disconnect`, `wacom_interrupt`, `wacom_setup`, `wacom_send_and_wait`, `wacom_handle_response`, and `wacom_handle_packet`. The serio ID table matches `SERIO_RS232` plus `SERIO_WACOM_IV`.

## Control Flow
Connect allocates state, opens the serio port, asks for model/version, configuration, and max coordinates, sends model-specific setup commands, configures input capabilities and ABS ranges, then registers input. Interrupt handling accumulates ASCII command responses until carriage return or timeout and binary packets until seven bytes are available. Packet parsing determines current tool, handles tool transitions, reports coordinates, pressure, buttons, and cursor wheel movement.

## Dependencies
The driver depends on the serio core, completions, input core APIs, string parsing, command writes through `serio_write()`, and upstream serial attachment that sets the serio protocol.

## Integration Points
It binds to serial ports created by mechanisms such as `serport`/inputattach that identify the protocol as Wacom IV. Input device naming and capabilities depend on model responses from the tablet.

## Risks
Setup depends on legacy ASCII command responses, some of which may omit carriage return and rely on timeout processing. Unsupported model strings fail probing. Binary packet framing relies on the high sync bit and can discard garbage on buffer overflow.

## Test/Build Signals
Build follows `CONFIG_TABLET_SERIAL_WACOM4`. Runtime signals include serio binding, successful model/config/coordinate queries, appropriate input name and ABS ranges, packet parsing after `ST` command, and clean unregistration on disconnect.
