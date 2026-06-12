# Research: sources/linux/include/uapi/linux/phantom.h

## Purpose
This header defines ioctl ABI for the Phantom haptic device driver, exposing register read/write operations and control constants.

## Important APIs/Data Structures
`struct phm_reg` carries one register index and value. `struct phm_regs` carries a count, mask, and up to eight values for multi-register operations. Ioctls include pointer-argument legacy forms `PHN_GET_REG`, `PHN_SET_REG`, `PHN_GET_REGS`, `PHN_SET_REGS`, a `PHN_NOT_OH` mode marker, and value-typed forms `PHN_GETREG`, `PHN_SETREG`, `PHN_GETREGS`, `PHN_SETREGS`. Control constants identify the control register and amplifier, button, IRQ, and zero-force values.

## Control Flow
Userspace uses ioctl calls to read or write one or multiple device registers. `PHN_NOT_OH` tells the driver the caller is not OpenHaptics and can use improved register update behavior. Control register bits can enable amplifier switching, report button state, and control IRQ behavior.

## Dependencies
The header includes `<linux/types.h>` and relies on ioctl macros from the UAPI environment.

## Integration Points
The ABI integrates haptic userspace libraries and applications with the Phantom device driver, including OpenHaptics compatibility and libphantom-style users.

## Risks
There are two ioctl styles for similar operations: older macros encode pointer types, newer macros encode struct values. Mixing them can break ioctl number expectations. Register writes can affect force output, so zero-force handling and amplifier switching require care.

## Test/Build Signals
Build tests should verify ioctl constants. Runtime tests should read registers, perform masked multi-register updates, invoke `PHN_NOT_OH`, and verify force output remains safe around `PHN_ZERO_FORCE`.
