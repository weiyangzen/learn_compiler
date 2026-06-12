# Research: sources/linux/arch/alpha/include/asm/sfp-machine.h

## Purpose
Provides Alpha architecture declarations, inline helpers, or constants from `sfp-machine.h` for in-kernel consumers.

## Important APIs/Data Structures
- Important macros/constants: `_SFP_MACHINE_H, _FP_W_TYPE_SIZE, _FP_W_TYPE, _FP_WS_TYPE, _FP_I_TYPE, _FP_MUL_MEAT_S, _FP_MUL_MEAT_D, _FP_MUL_MEAT_Q`.

## Control Flow
- Macro definitions such as `_SFP_MACHINE_H, _FP_W_TYPE_SIZE, _FP_W_TYPE, _FP_WS_TYPE` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Dependencies are minimal and mostly come from surrounding Alpha and generic kernel headers.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Much of the behavior is compile-time encoded in macros such as `_SFP_MACHINE_H, _FP_W_TYPE_SIZE, _FP_W_TYPE`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
