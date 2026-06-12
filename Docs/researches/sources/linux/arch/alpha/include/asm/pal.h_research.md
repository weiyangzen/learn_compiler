# Research: sources/linux/arch/alpha/include/asm/pal.h

## Purpose
Wraps Alpha PALcode entry points in inline kernel helpers for interrupts, MMU/TLB maintenance, processor state changes, and QEMU cserve hooks.

## Important APIs/Data Structures
- Key callable entry points: `qemu_get_walltime, qemu_get_alarm, qemu_set_alarm_rel, qemu_set_alarm_abs, qemu_get_vmtime`.
- Important macros/constants: `__ALPHA_PAL_H, __halt, imb, draina, __CALL_PAL_R0, __CALL_PAL_W1, __CALL_PAL_W2, __CALL_PAL_RW1`.

## Control Flow
- Mostly header-driven control flow: callers enter through inline helpers such as `qemu_get_walltime, qemu_get_alarm, qemu_set_alarm_rel, qemu_set_alarm_abs` and the logic expands at compile time.
- Macro definitions such as `__ALPHA_PAL_H, __halt, imb, draina` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `uapi/asm/pal.h`.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Heavy inline assembly or PALcode coupling makes behavior sensitive to compiler constraints, calling conventions, and emulator/firmware differences.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
