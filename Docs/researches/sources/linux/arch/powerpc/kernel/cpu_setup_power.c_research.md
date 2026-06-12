# Research: sources/linux/arch/powerpc/kernel/cpu_setup_power.c

## Purpose
Provides low-level POWER7/8/9/10 CPU setup and restore routines that initialize privileged registers, feature control SPRs, hypervisor state, and PMU state after CPU identification or resume paths.

## Important APIs/data structures
- `__setup_cpu_power7/8/9/10(unsigned long, struct cpu_spec *)`: boot-time setup hooks referenced from `struct cpu_spec`.
- `__restore_cpu_power7/8/9/10(void)`: secondary/resume restore hooks.
- Helpers such as `init_hvmode_206()`, `init_LPCR_ISA206()/ISA300()`, `init_FSCR*()`, `init_HFSCR()`, `init_PMU*()`, and `init_DEXCR()`.
- `struct cpu_spec`: the setup code mutates feature flags, especially `CPU_FTR_HVMODE` and POWER9 TM assist flags.

## Control flow
- Setup entrypoints first initialize architectural feature registers like FSCR/PMU/DEXCR.
- `init_hvmode_206()` checks `MSR_HV`; if HV mode is absent it clears hypervisor-related feature bits and exits early.
- Hypervisor-capable paths then program LPID, AMOR, PCR, LPCR, and HFSCR, with POWER9/10 additionally clearing `PSSCR` and `PID`.
- Restore entrypoints replay the same register programming, guarded by the current `MSR_HV` state.

## Dependencies
- Depends on PowerPC SPR definitions and helpers from `<asm/reg.h>`, `<asm/cputable.h>`, and `<asm/cpu_setup.h>`.
- Uses memory/order primitives from `<asm/synch.h>` and bit helpers from `<linux/bitops.h>`.

## Integration points
- Hooked from entries in `cpu_specs_book3s_64.h`.
- Consumed indirectly by `identify_cpu()` in `cputable.c`, which invokes `cpu_spec->cpu_setup`.
- Restore callbacks are used by CPU bringup/resume paths that rely on `cpu_spec->cpu_restore`.

## Risks
- Incorrect LPCR/HFSCR/PCR programming would affect interrupt delivery, stop-state wakeups, or user-visible facility exposure.
- Clearing feature bits when HV mode is unavailable is essential; missing that would advertise unsupported facilities.
- POWER generation differences are encoded manually, so adding new CPUs requires careful register compatibility review.

## Test/build signals
- Build-time signal is successful compilation under 64-bit Book3S POWER configurations with matching setup symbols.
- Runtime signals are correct PMU, SCV, TM, doorbell, and DEXCR availability after boot and CPU hotplug/resume.
