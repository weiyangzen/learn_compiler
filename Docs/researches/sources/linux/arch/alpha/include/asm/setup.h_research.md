# Research: sources/linux/arch/alpha/include/asm/setup.h

## Purpose
Provides Alpha architecture declarations, inline helpers, or constants from `setup.h` for in-kernel consumers.

## Important APIs/Data Structures
- Important macros/constants: `__ALPHA_SETUP_H, BOOT_PCB, BOOT_ADDR, BOOT_SIZE, KERNEL_START_PHYS, KERNEL_START, SWAPPER_PGD, INIT_STACK`.

## Control Flow
- Macro definitions such as `__ALPHA_SETUP_H, BOOT_PCB, BOOT_ADDR, BOOT_SIZE` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `uapi/asm/setup.h`.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Much of the behavior is compile-time encoded in macros such as `__ALPHA_SETUP_H, BOOT_PCB, BOOT_ADDR`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
