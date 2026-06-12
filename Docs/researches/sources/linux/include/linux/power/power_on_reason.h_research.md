# Research: sources/linux/include/linux/power/power_on_reason.h

## Purpose
Defines string constants for common system power-on or reset reasons.

## Important APIs/data structures
The header is macro-only. It defines `POWER_ON_REASON_REGULAR`, `POWER_ON_REASON_RTC`, `POWER_ON_REASON_WATCHDOG`, `POWER_ON_REASON_SOFTWARE`, `POWER_ON_REASON_RST_BTN`, `POWER_ON_REASON_CPU_CLK_FAIL`, `POWER_ON_REASON_XTAL_FAIL`, `POWER_ON_REASON_BROWN_OUT`, and `POWER_ON_REASON_UNKNOWN` as human-readable strings.

## Control flow
There is no executable control flow in this header. Platform or PMIC code can use these constants when converting hardware reset/power-on status into a displayable reason.

## Dependencies
Has no includes and no type dependencies beyond the C preprocessor.

## Integration points
Integrates by convention with PMIC, reset-controller, boot-reason, or platform power-management code that needs shared reason strings.

## Risks
The list is not exhaustive and the values are plain strings, not stable numeric ABI codes. Hardware-specific reasons need mapping to one of these labels or a separate extension.

## Test/build signals
Build signal is successful inclusion by platform code. Runtime validation is indirect: reported reason text should match known boot stimuli such as RTC wakeup, watchdog reset, reset button, brown-out, or regular power-up.
