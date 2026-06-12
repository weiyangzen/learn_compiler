# Research: sources/linux/arch/sh/include/asm/heartbeat.h

## Purpose
Declares the board heartbeat callback hook used by status LED or watchdog-style liveness indicators.

## Important APIs/Data Structures
- Key data structures or typed layouts include `struct heartbeat_data`.
- Important macros and constants include `__ASM_SH_HEARTBEAT_H`, `HEARTBEAT_INVERTED`.
- Direct include dependencies visible in the file are `<linux/timer.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<linux/timer.h>`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_SH_HEARTBEAT_H`, `HEARTBEAT_INVERTED` without falling back to generic definitions.
- File shape signal: this header is 19 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
