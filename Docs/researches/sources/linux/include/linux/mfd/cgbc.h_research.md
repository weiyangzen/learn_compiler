# Research: sources/linux/include/linux/mfd/cgbc.h

## Purpose
This header declares the internal device representation and command API for the Congatec Board Controller MFD driver.

## Important APIs/data structures
- `struct cgbc_version` stores feature, major, and minor revision values.
- `struct cgbc_device_data` stores session and command MMIO pointers, the active session ID, device pointer, version, and mutex protecting controller access.
- `cgbc_command()` is the exported command transaction API, accepting command/data buffers and returning a controller status byte.

## Control flow
Runtime flow is session-oriented: the core driver maps `io_session` and `io_cmd`, records the board-controller session ID/version, and child or core paths call `cgbc_command()` under the device lock to submit commands and retrieve status/data.

## Dependencies
The header uses `void __iomem`, `u8`, `struct device`, and `struct mutex` without explicit includes. It depends on MMIO accessors, device core types, mutex support, and the implementation of `cgbc_command()`.

## Integration points
MFD children use `struct cgbc_device_data` as shared parent state and call `cgbc_command()` for board-controller feature operations. Version data can gate feature-specific behavior.

## Risks
The include guard is incomplete: `#ifndef _LINUX_MFD_CGBC_H_` is present but there is no matching `#define`, so multiple inclusion is not prevented. Missing direct includes may make the header fragile under standalone inclusion. Command buffer sizes are explicit parameters, so callers must ensure they match the protocol exactly.

## Test/build signals
Compile all CGBC users with repeated and standalone header inclusion scenarios. Runtime signals include successful session establishment, serialized concurrent command calls, correct status propagation, and version-gated feature behavior.
