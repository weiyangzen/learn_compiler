# Research: sources/linux/arch/sh/kernel/cpu/shmobile/pm.c

## Purpose
Core SH Mobile suspend support. It owns the suspend notifier chains, stages the sleep/resume assembly blob plus board-specific self-refresh hooks into on-chip RAM, and registers platform suspend operations.

## Important APIs/Data Structures
- Key functions: `sh_mobile_call_standby()`, `sh_mobile_register_self_refresh()`, `sh_pm_enter()`, `sh_pm_init()`

## Control Flow
sh_mobile_register_self_refresh() lays out a sh_sleep_data header followed by copied entry code, board pre/post self-refresh snippets, and the resume blob at a fixed vector offset. sh_mobile_call_standby() notifies listeners, flushes caches when the MMU bit is set, and jumps into the staged on-chip routine. sh_pm_enter() implements suspend-to-memory using standby self-refresh, and late_initcall(sh_pm_init) installs platform_suspend_ops then chains into cpuidle setup.

## Dependencies
- Included headers indicate dependencies on `linux/init.h`, `linux/kernel.h`, `linux/io.h`, `linux/suspend.h`, `asm/suspend.h`, `linux/uaccess.h`, `asm/cacheflush.h`, `asm/bl_bit.h`.
- Lifecycle hooks are wired through initcalls: `sh_pm_init`.

## Integration Points
Ties together sleep.S, cpuidle.c, board-provided self-refresh callbacks, suspend_set_ops(), cache management, and BL-bit interrupt masking. The notifier heads provide explicit pre/post sleep integration for board code and peripheral drivers.

## Risks
This code depends on fixed ILRAM/RSMEM addresses and hand-built binary layout rules. Overrunning the on-chip buffer or copying incompatible board snippets corrupts the resume path. IRQ/BL-bit sequencing is also delicate because the system is partially suspended while transitioning.

## Test/Build Signals
- Build signals include the late_initcall and successful symbol resolution for sh_mobile_sleep_enter_* and sh_mobile_sleep_resume_* markers. Runtime signals are successful suspend-to-RAM entry, notifier execution, cache-coherent resume, and cpuidle registration after PM init.
- Observed initcall hooks in the source: `sh_pm_init`.
