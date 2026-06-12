# Research: sources/linux/arch/sh/include/asm/rtc.h

## Purpose
Selects the CPU-specific RTC register and helper definitions for the current SH family.

## Important APIs/Data Structures
- Key data structures or typed layouts include `struct sh_rtc_platform_info`.
- Important macros and constants include `_ASM_RTC_H`, `RTC_CAP_4_DIGIT_YEAR`.
- Direct include dependencies visible in the file are `<cpu/rtc.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<cpu/rtc.h>`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `_ASM_RTC_H`, `RTC_CAP_4_DIGIT_YEAR` without falling back to generic definitions.
- File shape signal: this header is 13 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
