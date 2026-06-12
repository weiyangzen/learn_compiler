# Research: sources/linux/arch/alpha/include/asm/parport.h

## Purpose
Provides Alpha architecture declarations, inline helpers, or constants from `parport.h` for in-kernel consumers.

## Important APIs/Data Structures
- Key callable entry points: `parport_pc_find_nonpci_ports`.
- Important macros/constants: `_ASM_AXP_PARPORT_H`.

## Control Flow
- Mostly header-driven control flow: callers enter through inline helpers such as `parport_pc_find_nonpci_ports` and the logic expands at compile time.
- Macro definitions such as `_ASM_AXP_PARPORT_H` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Dependencies are minimal and mostly come from surrounding Alpha and generic kernel headers.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Much of the behavior is compile-time encoded in macros such as `_ASM_AXP_PARPORT_H`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
