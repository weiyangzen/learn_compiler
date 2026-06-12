# Research: sources/linux/arch/alpha/include/asm/wrperfmon.h

## Purpose
Provides Alpha architecture declarations, inline helpers, or constants from `wrperfmon.h` for in-kernel consumers.

## Important APIs/Data Structures
- Important macros/constants: `__ALPHA_WRPERFMON_H, PERFMON_CMD_DISABLE, PERFMON_CMD_ENABLE, PERFMON_CMD_DESIRED_EVENTS, PERFMON_CMD_LOGGING_OPTIONS, PERFMON_CMD_INT_FREQ, PERFMON_CMD_ENABLE_CLEAR, PERFMON_CMD_READ`.

## Control Flow
- Macro definitions such as `__ALPHA_WRPERFMON_H, PERFMON_CMD_DISABLE, PERFMON_CMD_ENABLE, PERFMON_CMD_DESIRED_EVENTS` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Dependencies are minimal and mostly come from surrounding Alpha and generic kernel headers.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Much of the behavior is compile-time encoded in macros such as `__ALPHA_WRPERFMON_H, PERFMON_CMD_DISABLE, PERFMON_CMD_ENABLE`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
