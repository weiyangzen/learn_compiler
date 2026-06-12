# Research: sources/linux/arch/powerpc/kernel/idle.c

## Purpose
This file provides the generic PowerPC idle entry used by the scheduler, plus policy toggles for disabling platform power-save behavior and optionally enabling nap mode on supported CPUs.

## Important APIs/data structures
- Global policy knob: `cpuidle_disable`.
- Boot parameter handler: `powersave_off`.
- Main idle hook: `arch_cpu_idle`.
- Optional Power4/970 path: `power4_idle`.
- Sysctl state: `powersave_nap` and `powersave_nap_ctl_table`.
- Platform callback dependency: `ppc_md.power_save`.

## Control flow
- `powersave_off` processes `powersave=off`, clears the platform power-save callback, and marks idle power save as disabled.
- `arch_cpu_idle` drops the ppc64 runlatch, then either calls the platform-specific `ppc_md.power_save` routine or falls back to a lower hardware multithreading priority state.
- If the platform callback returns with interrupts enabled, `arch_cpu_idle` hard-disables them again so callers see the expected state.
- `power4_idle` is a specialized path for 970-class CPUs that checks CPU capability, policy, and pending interrupts, optionally flushes Altivec state visibility, and then enters the assembly nap path.
- The sysctl initcall registers `/proc/sys/kernel/powersave-nap` to toggle nap policy at runtime.

## Dependencies
- Machine descriptor and CPU feature infrastructure from `asm/machdep.h`, `asm/cputable.h`, `asm/runlatch.h`.
- Idle interrupt preparation helper `prep_irq_for_idle`.
- Assembly idle implementations such as `power4_idle_nap`.

## Integration points
- Called by generic scheduler idle code through `arch_cpu_idle`.
- Delegates hardware-specific behavior to `ppc_md.power_save`.
- Exposes user control through kernel command line and sysctl.

## Risks
- The interface explicitly allows platform idle functions to return with either interrupt state, so callers rely on this file to normalize behavior.
- Policy knobs can disable deeper idle states globally, which may affect performance/power unexpectedly.
- Specialized nap logic only exists under some configs, so behavior diverges across systems.

## Test/build signals
- Build gates include `CONFIG_PPC_970_NAP` and `CONFIG_SYSCTL`.
- Runtime signals are correct idle entry/exit, interrupt handling after idle, and observable policy changes from boot args or sysctl writes.
- No file-local tests exist.
