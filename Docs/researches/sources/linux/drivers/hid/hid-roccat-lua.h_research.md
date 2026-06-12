# Research: sources/linux/drivers/hid/hid-roccat-lua.h

## Purpose
This header defines the small ROCCAT Lua protocol surface used by `hid-roccat-lua.c`.

## Important APIs/Data Structures
`LUA_SIZE_CONTROL` defines an eight-byte control report. `LUA_COMMAND_CONTROL` is command ID 3. `struct lua_device` contains the mutex used to serialize control report sysfs access.

## Control Flow
The header has no executable control flow. The C file uses the size and command constants to generate the `control` binary attribute callbacks.

## Dependencies
It depends on Linux fixed-width types and the mutex type supplied by surrounding kernel includes.

## Integration Points
The definitions bind the Lua sysfs control file to the device's USB feature-report protocol.

## Risks
The protocol surface is intentionally narrow; extending Lua support would require adding new size and command constants. Incorrect size would cause all sysfs reads/writes to fail or transfer malformed reports.

## Test/Build Signals
Build verifies the constants and device struct compile with the C file. Runtime testing is the eight-byte control binary sysfs transfer.
