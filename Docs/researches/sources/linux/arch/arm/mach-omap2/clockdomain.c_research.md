# Research: sources/linux/arch/arm/mach-omap2/clockdomain.c

## Purpose
Implements the generic OMAP2/3/4/AM clockdomain framework: registration, dependency resolution, sleep/wakeup dependency management, hardware/software idle control, clock and hwmod usecount tracking, and optional context save/restore.

## Important APIs/data structures
- Global state: `clkdm_list`, `autodeps`, and `arch_clkdm`.
- Registration APIs `clkdm_register_platform_funcs()`, `clkdm_register_clkdms()`, `clkdm_register_autodeps()`, and `clkdm_complete_init()`.
- Lookup and iteration helpers `clkdm_lookup()`, `clkdm_for_each()`, and `clkdm_get_pwrdm()`.
- Dependency APIs `clkdm_add_wkdep()`, `clkdm_del_wkdep()`, `clkdm_add_sleepdep()`, `clkdm_del_sleepdep()`, and clear/read variants.
- Idle/wakeup APIs `clkdm_allow_idle*()`, `clkdm_deny_idle*()`, `clkdm_sleep()`, and `clkdm_wakeup()`.
- Framework hooks `clkdm_clk_enable()/disable()` and `clkdm_hwmod_enable()/disable()`.
- Context helpers `clkdm_save_context()` and `clkdm_restore_context()`.

## Control flow
Initialization begins by registering platform ops, then static clockdomain tables, then optional autodeps, and finally `clkdm_complete_init()` which denies idle on all domains, resolves dependency names to pointers, clears residual dependency registers, and on AM43xx installs a CPU PM notifier for context save/restore around cluster off-mode. At runtime, dependency APIs validate the relationship, lock the associated powerdomain, update software usecounts, and invoke SoC-specific `arch_clkdm` methods when transitions cross zero. Clock/hwmod enable paths increment usecounts and wake or prepare the clockdomain; disable paths decrement counts and sleep/idle the domain when the last user goes away.

## Dependencies
Depends on the powerdomain framework, SoC-specific `struct clkdm_ops` implementations, CPU/SoC detection, generic clk APIs, and optional CPU PM notifier support.

## Integration points
This is the central integration layer between mach-omap2 powerdomains, clocks, and hwmods. SoC-specific clockdomain data files register definitions here, and the TI clock low-level ops in `clock.c` point back into this framework for clockdomain gating.

## Risks
The framework mixes generic logic with legacy features such as autodeps and multiple generations of hardware capability. A bug in dependency accounting or usecount transitions can strand domains awake or asleep incorrectly. There is also at least one notable maintenance smell: `clkdm_add_sleepdep()` and `clkdm_del_sleepdep()` look up `wkdep_srcs` before locking, while the lockless implementations operate on `sleepdep_srcs`, so pointer validation paths must stay aligned carefully.

## Test/build signals
Build linkage against `powerdomain` and SoC-specific ops is essential. Runtime signals are mostly indirect: successful boot-time clockdomain registration, correct low-power transitions, absence of underflow warnings, and proper context restore on AM43xx off-mode resumes. Debug output exists but is mostly `pr_debug` gated.
