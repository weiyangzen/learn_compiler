# Research: sources/linux/arch/sh/include/asm/suspend.h

## Purpose
Defines SH suspend state structures and architecture power-management save/restore hooks.

## Important APIs/Data Structures
- Primary callable routines include `sh_mobile_call_standby`, `sh_mobile_setup_cpuidle`, `sh_mobile_register_self_refresh`.
- Key data structures or typed layouts include `struct swsusp_arch_regs`, `struct sh_sleep_regs`, `struct sh_sleep_data`.
- Important macros and constants include `_ASM_SH_SUSPEND_H`, `SH_MOBILE_SLEEP_BOARD`, `SH_MOBILE_SLEEP_CPU`, `SH_MOBILE_PRE(x)`, `SH_MOBILE_POST(x)`, `SUSP_SH_SLEEP`, `SUSP_SH_STANDBY`, `SUSP_SH_RSTANDBY`, ....
- Direct include dependencies visible in the file are `<linux/notifier.h>`, `<asm/ptrace.h>`.

## Control Flow
- The file's executable flow is concentrated in `sh_mobile_call_standby`, `sh_mobile_setup_cpuidle`, `sh_mobile_register_self_refresh`, which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<linux/notifier.h>`, `<asm/ptrace.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_CPU_IDLE`.
- Cross-file linkage is visible through extern declarations like `sh_mobile_pre_sleep_notifier_list`, `sh_mobile_post_sleep_notifier_list`, `sh_mobile_sleep_supported`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Core task-state or context-switch mistakes usually manifest as crashes, corrupted register restore, or failures that only show up after interrupts, signals, or scheduling pressure.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `sh_mobile_call_standby`, `sh_mobile_setup_cpuidle`, `sh_mobile_register_self_refresh`.
- File shape signal: this header is 97 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
