# Research: sources/linux/arch/alpha/include/asm/special_insns.h

## Purpose
Provides Alpha architecture declarations, inline helpers, or constants from `special_insns.h` for in-kernel consumers.

## Important APIs/Data Structures
- Important enums: `implver_enum, amask_enum`.
- Important macros/constants: `__ALPHA_SPECIAL_INSNS_H, implver, amask`.

## Control Flow
- Macro definitions such as `__ALPHA_SPECIAL_INSNS_H, implver, amask` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Dependencies are minimal and mostly come from surrounding Alpha and generic kernel headers.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Heavy inline assembly or PALcode coupling makes behavior sensitive to compiler constraints, calling conventions, and emulator/firmware differences.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
