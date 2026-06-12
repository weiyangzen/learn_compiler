# Research: sources/linux/include/uapi/linux/uleds.h

## Purpose
This header defines the userspace LED device creation ABI for the uleds subsystem.

## Important APIs/Data Structures
`LED_MAX_NAME_SIZE` fixes the maximum exported LED name length. `struct uleds_user_dev` carries the LED name and maximum brightness.

## Control Flow
Userspace writes a `uleds_user_dev` description to the uleds device to create a virtual LED. Subsequent subsystem behavior is driven through the LED class interfaces exposed by the kernel.

## Dependencies
The file is self-contained and uses plain C types.

## Integration Points
It connects LED simulation or userspace-backed LEDs with the kernel LED class.

## Risks
Names must fit the fixed-size field and should be terminated by callers. `max_brightness` must be meaningful for LED class consumers.

## Test/Build Signals
Build signals are inclusion and structure layout. Runtime signals include creation of a virtual LED and expected brightness control through LED class sysfs interfaces.
