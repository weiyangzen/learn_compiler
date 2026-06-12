# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-is-errno.h

## Purpose
This header defines the FIMC-IS firmware error namespace and declares the string conversion helper.

## Important APIs/data structures
It defines `IS_ERROR_VER`, the main firmware error enum covering general, sensor, ISP, DRC, scaler, ODC, DIS, TDNR, FD, and unknown ranges, the timeout flag `IS_ERROR_TIME_OUT_FLAG`, and the `enum fimc_is_error` parameter-validation error codes for common, control, OTF input/output, DMA input/output, sensor, ISP, FD, and scaler parameter blocks. It declares `fimc_is_strerr()`.

## Control flow
There is no executable flow. The values are consumed by firmware-reply parsing and parameter error reporting.

## Dependencies
The header has no include dependencies of its own. It is included by FIMC-IS core and parameter code.

## Integration points
`fimc-is-errno.c` maps many of these constants to strings. `fimc-is-param.c` uses `ERROR_FD_NONE` and other parameter-level constants when building parameter blocks.

## Risks
Firmware compatibility is the main risk: enum values must match the firmware contract. The header contains broader error coverage than the string mapper, so diagnostics can lose specificity. Leading-zero version literals such as `011` are C octal constants, though this value is only descriptive.

## Test/build signals
Build signals are successful references from FIMC-IS source. Runtime signals include meaningful log output for firmware negative replies and correct parameter error fields copied into shared memory.
