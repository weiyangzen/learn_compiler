# Research: sources/linux/arch/powerpc/platforms/pasemi/idle.c

## Purpose
Registers PA Semi idle and wakeup handling policy for CPU power-saving modes. It chooses between assembly power-save entries and repairs wake-from-system-reset behavior.

## Important APIs/Data Structures
Defines `struct sleep_mode`, the mode table containing `"spin"` and `"doze"`, `pasemi_system_reset_exception()`, `pasemi_idle_init()`, and the early boot parameter parser `idle_param()`. It relies on assembly entry points `idle_spin()` and `idle_doze()` declared in `pasemi.h`.

## Control Flow
An early parameter can choose the idle mode before late init. `pasemi_idle_init()` installs a system-reset exception hook, selects the chosen power-save entry as `ppc_md.power_save`, and disables deeper modes if cpufreq support is unavailable; the exception handler examines SRR1 wake bits, repairs the return IP, rearms decrementer wakeups, restores astate, and marks recoverable wakes handled.

## Dependencies
Depends on the power-save assembly stubs, PowerPC wakeup-status bits, optional `CONFIG_PPC_PASEMI_CPUFREQ` hooks for astate restoration, and the generic machine descriptor. It is activated through a machine late initcall.

## Integration Points
Augments the PA Semi machine descriptor after the main board setup is complete. It connects low-level wake semantics from `powersave.S` to the generic idle loop and system reset exception infrastructure.

## Risks
Wake handling occurs in a delicate exception context where not all interrupts can be serviced, so mistakes can cause lost wake reasons or recursive faults. The fallback behavior when cpufreq support is absent also means requested low-power modes may silently degrade to spinning.

## Test/Build Signals
Build signal is successful linkage with `powersave.o` and optional cpufreq stubs. Runtime signal is correct reporting of the chosen idle mode, successful wake from decrementer/external events, and absence of crashes in the system-reset exception path.
