# Research: sources/linux/drivers/platform/goldfish/goldfish_pipe_qemu.h

## Purpose
This header defines the guest/host ABI constants for the Goldfish QEMU pipe device. The values must match QEMU’s `goldfish_pipe.h`.

## Important APIs/Data Structures
Enums define poll flags, error codes, wake flags, close reasons, per-pipe flag bits, MMIO register offsets, and command codes. Key command codes include open, close, poll, read, write, wake-on-read, wake-on-write, and wake-on-done-I/O.

## Control Flow
There is no executable control flow. `goldfish_pipe.c` uses these constants to interpret host status, program MMIO registers, and update per-pipe state.

## Dependencies
The header is self-contained aside from C enum support and include guards. It is tightly coupled to the external QEMU device model.

## Integration Points
This is the ABI bridge between the Linux guest driver and the Goldfish QEMU implementation. Register offsets such as `PIPE_REG_CMD`, `PIPE_REG_VERSION`, and `PIPE_REG_GET_SIGNALLED` are used for MMIO communication.

## Risks
Any mismatch with QEMU constants can break compatibility or corrupt command interpretation. Error values are negative protocol codes and must be converted to Linux errno by the driver.

## Test/Build Signals
Build validation is inclusion by `goldfish_pipe.c`. Runtime validation is successful command execution and correct interpretation of poll, wake, and error status from the emulator.
