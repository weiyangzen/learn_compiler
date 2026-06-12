# Research: sources/linux/arch/mips/loongson2ef/common/pm.c

## Purpose
- Provides shared suspend-to-wait support for Loongson 2E/2F boards, with weak hooks for board-specific wake events and device quiesce/resume.

## Important APIs/Data Structures
- `arch_suspend_disable_irqs()` and `arch_suspend_enable_irqs()` snapshot and restore i8259 and Bonito interrupt masks around suspend.
- `loongson_pm_ops` exposes `.valid` and `.enter` callbacks that ultimately call `loongson_suspend_enter()`.

## Control Flow
- Suspend entry runs `mach_suspend()`, programs wake sources through `setup_wakeup_events()`, stops perf counters, enters CPU wait mode via `LOONGSON_CHIPCFG`, loops until `wakeup_loongson()` says the event is acceptable, then resumes and calls `mach_resume()`.

## Dependencies
- Depends on CP0 register access, Bonito and i8259 masking, and board overrides provided by Lemote-specific suspend code.

## Integration Points
- This is the generic suspend substrate for `lemote-2f/pm.c`; other boards can override only the wake-policy hooks.

## Risks
- Weak default wake handling always accepts wakeup, so missing board overrides can lead to shallow or unreliable suspend semantics.

## Test/Build Signals
- Built when suspend is enabled; runtime signals are successful entry/exit from standby or mem states without losing interrupt mask state.
