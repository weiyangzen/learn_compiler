# Research: sources/linux/arch/x86/kernel/cpu/bus_lock.c

## Purpose
`bus_lock.c` implements x86 split-lock and bus-lock detection policy. It detects whether hardware support is present, parses the `split_lock_detect=` boot policy, programs the relevant MSRs, throttles offenders in warning mode, and delivers either warnings or `SIGBUS` for user and guest faults.

## Important APIs/Data Structures
- Core policy state is `enum split_lock_detect_state` with `sld_off`, `sld_warn`, `sld_fatal`, and `sld_ratelimit`.
- Global state includes `sld_state`, `msr_test_ctrl_cache`, `cpu_model_supports_sld`, `bld_ratelimit`, `sysctl_sld_mitigate`, and the semaphore `buslock_sem`.
- Workqueue-based mitigation uses global delayed work `sl_reenable_unlock` and per-CPU delayed work `sl_reenable`.
- Key entry points are `sld_setup()`, `split_lock_init()`, `bus_lock_init()`, `handle_guest_split_lock()`, `handle_user_split_lock()`, and `handle_bus_lock()`.
- Optional sysctl exposure comes from `kernel/split_lock_mitigate` when `CONFIG_PROC_SYSCTL` is enabled.

## Control Flow
- Early boot calls `sld_setup()`, which first probes hardware support through `split_lock_setup()`, then parses the command line via `sld_state_setup()`, and finally logs the chosen behavior with `sld_state_show()`.
- `split_lock_setup()` whitelists CPUs that safely support `MSR_TEST_CTRL` split-lock detection, including model-based fallback when `IA32_CORE_CAPABILITIES` is absent. Supported CPUs are then verified by toggling `MSR_TEST_CTRL_SPLIT_LOCK_DETECT`.
- Runtime CPU init calls `split_lock_init()` and `bus_lock_init()`. The first configures `MSR_TEST_CTRL`; the second configures `MSR_IA32_DEBUGCTLMSR` for bus-lock `#DB` delivery when split-lock `#AC` is not the selected mechanism.
- Warning mode routes through `split_lock_warn()`: it rate-limits pain by sleeping, optionally serializes offenders with `buslock_sem`, schedules delayed re-enable work, then temporarily disables detection on the current CPU to let progress continue.
- Fault handling diverges by context. `handle_guest_split_lock()` and `handle_user_split_lock()` either warn-and-continue or cause `SIGBUS`, while `handle_bus_lock()` enforces ratelimit/warn/fatal policy for bus-lock debug traps.
- CPU hotplug cleanup uses `splitlock_cpu_offline()` so a core does not remain with detection disabled if delayed work migrates away.

## Dependencies
- Relies on x86 CPUID and model matching helpers, MSR accessors, trap definitions, command-line parsing, workqueues, semaphores, ratelimit infrastructure, and CPU hotplug callbacks.
- Assumes CPU bug and capability discovery has already set `X86_FEATURE_SPLIT_LOCK_DETECT`, `X86_FEATURE_BUS_LOCK_DETECT`, and related model/capability information.
- Integrates with KVM through `handle_guest_split_lock()` being exported for guest fault processing.

## Integration Points
- Called from CPU initialization in `common.c` through `bus_lock_init()`, while `sld_setup()` is triggered during early CPU identification.
- User-visible policy is controlled by the `split_lock_detect=` boot parameter and, when configured, by the `kernel.split_lock_mitigate` sysctl.
- Trap handlers in x86 fault/debug paths delegate actual split-lock and bus-lock consequences to the helpers in this file.
- Hotplug integration uses `cpuhp_setup_state()` to fix per-core MSR state during CPU offline events.

## Risks
- The file intentionally avoids touching `MSR_TEST_CTRL` on non-whitelisted parts because even writing zero can be unsafe; incorrect model detection is high-risk.
- Detection state is effectively per-core while the code treats it almost like per-CPU; sibling timing and hotplug migration are therefore subtle.
- Warning mode trades correctness for progress by temporarily disabling detection, so delayed-work failures or ordering issues can leave a core less protected than intended.
- Behavior differs between split-lock `#AC` and bus-lock `#DB`, so policy changes can shift from precise fault attribution to rate-limited debug trapping.

## Test/Build Signals
- Build signals include `CONFIG_PROC_SYSCTL` controlling sysctl registration.
- Boot logs report whether MSR probing succeeded, whether the kernel will warn or send `SIGBUS`, and whether bus-lock ratelimiting is active.
- Runtime signals are visible through delivered `#AC`/`#DB` warnings, `SIGBUS` outcomes, and correct recovery after CPU offline/online cycles.
- A practical regression signal is whether ratelimit mode continues to re-enable detection correctly after warning bursts and hotplug activity.
