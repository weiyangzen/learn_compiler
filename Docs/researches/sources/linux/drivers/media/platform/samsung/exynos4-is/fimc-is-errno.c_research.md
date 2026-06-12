# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-is-errno.c

## Purpose
This file translates FIMC-IS firmware error codes into printable string names for diagnostics.

## Important APIs/data structures
The only exported function is `fimc_is_strerr(unsigned int error)`. It consumes error constants from `fimc-is-errno.h`, including the high-bit `IS_ERROR_TIME_OUT_FLAG`.

## Control flow
`fimc_is_strerr()` first masks off the timeout flag, then returns string literals through a switch covering general, sensor, ISP, DRC, and FD errors. Unknown values return `"Unknown"`.

## Dependencies
It depends directly on `fimc-is-errno.h`. The active caller in the listed files is the FIMC-IS interrupt handler, which logs `IH_REPLY_NOT_DONE` errors.

## Integration points
`fimc-is.c` calls this function when firmware returns a negative reply. The strings are part of kernel log diagnostics rather than user ABI.

## Risks
The switch does not cover every enum constant declared in the header, so some valid firmware errors still print `"Unknown"`. Because the timeout flag is stripped before matching, logs must separately check the flag if timeout detail matters; `fimc-is.c` does this.

## Test/build signals
Build signals are successful linkage into the `exynos-fimc-is` object. Runtime signals are readable error names in logs when firmware returns `IH_REPLY_NOT_DONE`, especially for parameter-setting failures.
