# Research: sources/linux/drivers/misc/ibmasm/dot_command.c

## Purpose
Handles IBM ASM dot-command protocol dispatch and constructs built-in dot commands used during driver initialization and removal.

## Important APIs/Data Structures
Public functions are `ibmasm_receive_message()`, `ibmasm_send_driver_vpd()`, and `ibmasm_send_os_state()`. It uses `struct dot_command_header`, `struct command`, and a local packed `struct os_state_command`.

## Control Flow
Incoming interrupt data is cast to a dot-command header, sized with `get_dot_command_size()`, clamped to the received message size, and dispatched by type to event, command response, or heartbeat handlers. `ibmasm_send_driver_vpd()` allocates a 32-byte command, fills command `4.3.5.10`, writes the driver VPD string, executes it, waits, and returns `-ENODEV` on incomplete status. `ibmasm_send_os_state()` similarly sends command `4.3.6` with OS up/down state.

## Dependencies
Depends on command allocation/execution from `command.c`, protocol helpers from `dot_command.h`, event/heartbeat handlers from `ibmasm.h`, and low-level interrupt delivery from `lowlevel.c`.

## Integration Points
Probe sends VPD and OS-up before adding the service processor to ibmasmfs. Remove sends OS-down before heartbeat shutdown. Interrupt handling routes all service-processor messages through this file.

## Risks
Incoming message validation is minimal: it checks zero size and clamps oversized commands, but header fields still drive dispatch. Built-in command buffers assume fixed protocol byte sequences. The VPD path uses `strcat()` into a small command buffer, relying on `IBMASM_DRIVER_VPD` length.

## Test/Build Signals
Runtime signals include successful probe-time VPD and OS-up responses, OS-down response on remove, event delivery through ibmasmfs, heartbeat replies, and command-response completion.
