# Research: sources/linux/arch/sh/include/asm/push-switch.h

## Purpose
Declares the platform push-switch notifier hook used by boards that expose hardware buttons through architecture support code.

## Important APIs/Data Structures
- Key data structures or typed layouts include `struct push_switch`, `struct push_switch_platform_info`.
- Important macros and constants include `__ASM_SH_PUSH_SWITCH_H`.
- Direct include dependencies visible in the file are `<linux/timer.h>`, `<linux/interrupt.h>`, `<linux/workqueue.h>`, `<linux/platform_device.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<linux/timer.h>`, `<linux/interrupt.h>`, `<linux/workqueue.h>`, `<linux/platform_device.h>`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_SH_PUSH_SWITCH_H` without falling back to generic definitions.
- File shape signal: this header is 32 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
