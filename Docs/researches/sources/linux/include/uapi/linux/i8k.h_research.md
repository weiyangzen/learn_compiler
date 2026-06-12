# Research: sources/linux/include/uapi/linux/i8k.h

## Purpose
This header defines the Dell i8k SMM/proc ioctl ABI for fan, temperature, power, function-key, BIOS, and machine information. It also names the legacy proc path and format version.

## Important APIs and Data Structures
`I8K_PROC` and `I8K_PROC_FMT` identify the legacy proc interface. Ioctls include BIOS version, machine ID, power status, function-key status, temperature, fan speed/state get, and fan set. Constants define left/right fan IDs, fan speeds, volume keys, and AC/battery power states.

## Control Flow
User space queries the proc or ioctl interface for platform information, reads temperature and fan state/speed, and may set a fan level for a selected fan.

## Dependencies
The header relies on ioctl macros and `size_t` from the inclusion environment; it does not include other headers itself.

## Integration Points
It integrates with the i8k platform driver and monitoring/fan-control utilities for supported Dell systems.

## Risks
Some ioctl comments note historical size mistakes. Fan control is platform-specific, and unsupported or wrong fan IDs must be handled. `I8K_FAN_AUTO` aliases the turbo value, which can be confusing.

## Test and Build Signals
Build signals include i8k monitoring tools compiling. Runtime signals include readable BIOS/machine data, plausible temperature, fan speed/state queries, power status, and controlled fan set behavior on supported hardware.
