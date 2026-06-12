# Research: sources/linux/arch/sh/kernel/cpu/shmobile/cpuidle.c

## Purpose
Registers the SH Mobile cpuidle driver and maps cpuidle C-states onto the suspend modes supported by the shared SH Mobile sleep backend.

## Important APIs/Data Structures
- Key functions: `cpuidle_sleep_enter()`, `sh_mobile_setup_cpuidle()`

## Control Flow
cpuidle_sleep_enter() translates a requested cpuidle state into the best mode allowed by the local allowed_mode policy, then calls sh_mobile_call_standby() with the selected suspend bitmask. sh_mobile_setup_cpuidle() clears CPUIDLE_FLAG_UNUSABLE on deeper states when sh_mobile_sleep_supported advertises self-refresh or standby support, then registers the driver.

## Dependencies
- Included headers indicate dependencies on `linux/init.h`, `linux/kernel.h`, `linux/io.h`, `linux/suspend.h`, `linux/cpuidle.h`, `linux/export.h`, `asm/suspend.h`, `linux/uaccess.h`.

## Integration Points
Hooks into the generic cpuidle framework through a static cpuidle_driver and into SH Mobile suspend code through sh_mobile_call_standby() and sh_mobile_sleep_supported exported by pm.c.

## Risks
The allowed_mode policy is conservative and currently starts from plain sleep, so deeper states only become reachable through the advertised support bits. Any mismatch between state flags and real platform support could cause an idle path to enter a suspend mode that the board cannot resume from.

## Test/Build Signals
- Build signals are successful compilation against the cpuidle framework and linkage to the shared suspend helpers. Runtime signals are cpuidle registration, visible C1/C2/C3 state availability matching support flags, and stable resume from idle on SH Mobile boards.
