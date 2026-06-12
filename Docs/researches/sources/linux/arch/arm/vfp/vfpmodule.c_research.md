# Research: sources/linux/arch/arm/vfp/vfpmodule.c

## Purpose
This file is the operational core of ARM VFP support. It detects VFP/NEON capabilities, manages lazy per-thread FP context switching, handles undefined-instruction traps for user-space VFP operations, emulates bounced instructions when necessary, delivers `SIGFPE`, supports signal-frame save/restore, CPU power management, CPU hotplug, and optional kernel-mode NEON sections.

## Important APIs/data structures
- State ownership and synchronization:
  - `vfp_current_hw_state[NR_CPUS]`
  - `vfp_state_hold()`, `vfp_state_release()`
  - `vfp_state_in_hw()`, `vfp_force_reload()`
  - `vfp_sync_hwstate()`, `vfp_flush_hwstate()`
- Thread lifecycle hooks:
  - `vfp_thread_flush()`, `vfp_thread_exit()`, `vfp_thread_copy()`
  - `vfp_notifier()` / `vfp_notifier_block`
- Exception/emulation pipeline:
  - `vfp_raise_sigfpe()`
  - `vfp_raise_exceptions()`
  - `vfp_emulate_instruction()`
  - `VFP_bounce()`
  - `vfp_support_entry()`
  - `vfp_kmode_exception()`
- User-state ABI helpers:
  - `vfp_preserve_user_clear_hwstate()`
  - `vfp_restore_user_hwstate()`
- CPU PM / hotplug:
  - `vfp_pm_suspend()`, `vfp_pm_resume()`
  - `vfp_cpu_pm_notifier()`
  - `vfp_starting_cpu()`, `vfp_dying_cpu()`
- Kernel NEON API:
  - `kernel_neon_begin()`
  - `kernel_neon_end()`
- Discovery/init:
  - `vfp_detect()`
  - `vfp_init()`
  - undef hooks `vfp_support_hook`, `neon_support_hook[]`, `vfp_detect_hook`

## Control flow
- Initialization starts in `vfp_init()`: it enables coprocessor access on online CPUs, probes `FPSID` via a temporary undef hook, derives VFP architecture and optional NEON/VFPv3/VFPv4/ASIMD HWCAPs, registers hotplug state, installs undef hooks, registers the thread notifier, and initializes CPU PM handling.
- Normal task switching is lazy. `vfp_notifier()` disables the VFP on `THREAD_NOTIFY_SWITCH` so the next FP use traps and restores state on demand; flush/copy/exit callbacks reset or duplicate saved state as needed.
- User-space FP access traps into `vfp_support_entry()`. If the VFP is disabled, it enables access, checks whether the current CPU already holds the task’s latest VFP context, saves someone else’s state if needed, restores the current thread’s state, and retries. If an exception is pending, it advances `PC` and enters `VFP_bounce()`.
- `VFP_bounce()` clears trap bits so the handler can inspect registers, identifies the trapped instruction and auxiliary state, invokes `vfp_single_cpdo()`, `vfp_double_cpdo()`, or related emulation paths via `vfp_emulate_instruction()`, updates FPSCR and raises synchronous `SIGFPE` if an enabled exception was generated.
- `vfp_sync_hwstate()` and `vfp_flush_hwstate()` underpin signal save/restore and context management by synchronizing hardware state back to `thread->vfpstate` or forcing a reload on next use.
- `kernel_neon_begin()` / `kernel_neon_end()` carve out non-preemptible kernel regions that may use NEON/VFP registers after saving any live user state.

## Dependencies
- ARM VFP control-register helpers from `vfpinstr.h`.
- Register save/restore helpers from `vfphw.S`.
- Single/double software emulators in `vfpsingle.c` and `vfpdouble.c`.
- Thread notifier, CPU PM, CPU hotplug, perf, signal-delivery, and HWCAP infrastructure from core ARM/kernel headers.

## Integration points
- Hooks into ARM undefined-instruction trap handling through `register_undef_hook()`.
- Updates `elf_hwcap` so user space sees VFP/NEON capability bits.
- Exports `kernel_neon_begin/end` and state sync helpers used elsewhere in the ARM kernel.
- Participates in signal ABI via `struct user_vfp` and `struct user_vfp_exc`.

## Risks
- This is concurrency-sensitive code spanning traps, preemption, SMP migration, hotplug, and PM; bugs can corrupt floating-point state across tasks or CPUs.
- Lazy restore/save logic is correct only if `vfp_current_hw_state` and `thread->vfpstate.hard.cpu` stay coherent.
- Kernel-mode NEON use is deliberately constrained; misuse can produce hard-to-diagnose corruption or BUG paths.
- Unsupported kernel-mode bounced instructions are treated as critical bugs.

## Test/build signals
- Builds as the central `vfpmodule.o` object.
- Positive runtime signals include clean FP task switching, correct signal-frame save/restore, successful NEON HWCAP detection, and proper `SIGFPE` generation on enabled FP exceptions.
- Negative signals include `BUG`/`pr_crit` paths in kernel mode, wrong user FP state after scheduling, or failures after CPU PM/hotplug transitions.
