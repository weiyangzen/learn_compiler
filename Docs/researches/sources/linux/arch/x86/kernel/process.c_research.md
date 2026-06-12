# Research: sources/linux/arch/x86/kernel/process.c

## Purpose
This is the shared x86 process-management backend used by both 32-bit and 64-bit task-switch code. It covers task/thread duplication and teardown, fork frame setup, PKRU/TSC/CPUID controls, TSS I/O bitmap management, speculation-mitigation context switching, idle selection, CPU stop paths, and the x86 side of `arch_prctl`.

## Important APIs/Data Structures
Notable APIs include `arch_dup_task_struct()`, `arch_release_task_struct()`, `exit_thread()`, `copy_thread()`, `flush_thread()`, `disable_TSC()`, `set_tsc_mode()`, `arch_setup_new_exec()`, `native_tss_update_io_bitmap()`, `speculation_ctrl_update()`, `speculation_ctrl_update_current()`, `__switch_to_xtra()`, `arch_cpu_idle()`, `stop_this_cpu()`, `arch_align_stack()`, `arch_randomize_brk()`, `__get_wchan()`, and `SYSCALL_DEFINE2(arch_prctl)`. Major state objects are the per-CPU `cpu_tss_rw`, `__tss_limit_invalid`, `cache_state_incoherent`, `msr_misc_features_shadow`, and the per-core/shared `ssb_state`.

## Control Flow
`copy_thread()` builds the child’s fork frame, preserves FSGS state on 64-bit, allocates a shadow stack if needed, clones FPU state, and special-cases kernel threads. `__switch_to_xtra()` runs only when relevant thread flags differ and updates I/O bitmap visibility, user-return notifiers, block-step, CR4.TSD, CPUID faulting, and SSBD/STIBP state. Idle routing is selected once in `select_idle_routine()` based on boot parameters and CPU features, with `mwait_idle()` and `tdx_halt()` as alternatives to `default_idle()`.

## Dependencies
It depends on scheduler core, thread flags, FPU/xstate, shadow stack support, MSR helpers, cpuidle, speculation-control infrastructure, TDX/guest hooks, VM86, I/O bitmap code, unwind helpers, and ptrace/hw-breakpoint cleanup.

## Integration Points
Architecture-specific `__switch_to()` implementations in `process_32.c` and `process_64.c` call `switch_to_extra()`. Seccomp/prctl code uses the CPUID/speculation control helpers. Reboot and crash flows reuse `stop_this_cpu()` and `cache_state_incoherent`. User-facing `arch_prctl` requests for CPUID and xstate permissions terminate here.

## Risks
This file coordinates many hot-path per-task and per-CPU states. Incorrect TIF flag handling can desynchronize hardware state from thread flags; speculation-control updates have shared-core behavior on some AMD parts; and idle selection or CPU stop bugs show up as hangs, missed mitigations, or subtle context leaks.

## Test/Build Signals
Build behavior changes heavily with `CONFIG_X86_64`, `CONFIG_X86_IOPL_IOPERM`, `CONFIG_SMP`, shadow stack, TDX, and speculation-mitigation configs. Runtime signals are successful fork/exec/context-switch behavior, correct `arch_prctl` semantics, and boot logs for idle-path selection or AMD C1E workarounds.
