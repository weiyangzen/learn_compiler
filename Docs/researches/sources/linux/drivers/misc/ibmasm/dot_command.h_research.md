# Research: sources/linux/drivers/misc/ibmasm/dot_command.h

## Purpose
Defines the IBM ASM dot-command protocol header, message type constants, and helper functions for command sizing and timeout selection.

## Important APIs/Data Structures
`struct dot_command_header` is packed and contains type, command length, data length, status, and reserved byte. Constants include `sp_write`, `sp_read`, `sp_command_response`, `sp_event`, and `sp_heartbeat`. Helpers are `get_dot_command_size()` and `get_dot_command_timeout()`.

## Control Flow
`get_dot_command_size()` returns header plus command and data lengths. `get_dot_command_timeout()` inspects protocol command bytes and chooses the extra timeout for dot commands `6.3.1`, `7.1`, or any `8.x`; otherwise it returns the normal timeout.

## Dependencies
Uses integer types and timeout constants from `ibmasm.h`, which includes this header from C files after including the main driver header.

## Integration Points
Used by low-level send code to size outgoing I2O payloads, ibmasmfs command writes to validate user-supplied dot commands, and built-in command construction.

## Risks
The helpers trust that `buffer` points to at least a complete header and enough command bytes for timeout inspection. Packed layout is required for service-processor ABI compatibility. Timeout classification is hard-coded to known protocol command numbers.

## Test/Build Signals
Compile-time signal is successful inclusion by command, dot-command, heartbeat, reverse-heartbeat, and filesystem code. Runtime signals include correct rejection of undersized ibmasmfs writes and long-running commands not timing out prematurely.
