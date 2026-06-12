# Research: sources/linux/include/uapi/linux/ppdev.h

## Purpose
Defines the userspace ioctl ABI for the parallel-port character device `/dev/parport*`.

## Important APIs/Data Structures
Exports `PP_IOCTL` magic, data/control/status ioctls, claim/release/yield/exclusive operations, negotiation and phase controls, timeout controls, mode/flag queries, and `struct ppdev_frob_struct` for masked control-bit updates.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 28 ioctl-style command encodings. Representative structs: `ppdev_frob_struct`. Representative enums: none found in this header. Representative macros: `_UAPI_LINUX_PPDEV_H`, `PP_IOCTL`, `PPSETMODE`, `PPRSTATUS`, `PPWSTATUS`, `PPRCONTROL`, `PPWCONTROL`, `PPFCONTROL`, `PPRDATA`, `PPWDATA`, `PPRECONTROL`, `PPWECONTROL`, `PPRFIFO`, `PPWFIFO`, `PPCLAIM`, `PPRELEASE`.

## Control Flow
A userspace process opens a ppdev node, claims the port, configures mode or data direction, exchanges data/control/status bytes, handles interrupts or timeouts, then releases the port.

## Dependencies
Includes `linux/ioctl.h` and `linux/time.h`; ioctl payloads use `int`, `unsigned char`, `unsigned int`, and `struct timeval`. Include guard: `_UAPI_LINUX_PPDEV_H`. Representative ioctl commands: `_UAPI_LINUX_PPDEV_H`, `PPSETMODE`, `PPRSTATUS`, `PPWSTATUS`, `PPRCONTROL`, `PPWCONTROL`, `PPFCONTROL`, `PPRDATA`, `PPWDATA`, `PPRECONTROL`, `PPWECONTROL`, `PPRFIFO`, `PPWFIFO`, `PPCLAIM`, `PPRELEASE`, `PPYIELD`.

## Integration Points
Used by printer/scanner utilities, bit-banging tools, IEEE1284 negotiation code, and the kernel ppdev/parport subsystem.

## Risks
Several obsolete ioctl encodings are preserved for compatibility. Timeout structs can have compat-layout concerns, and incorrect claim/release ordering can interfere with other parport users.

## Test/Build Signals
Signals include ppdev driver build coverage, userspace ioctl compile tests, claim/release smoke tests with loopback or emulated parport hardware, and compat tests for timeval ioctls.
