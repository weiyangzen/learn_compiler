# Research: sources/linux/arch/arm64/kernel/process.c

## Purpose
- Houses arm64 task lifecycle, CPU shutdown/restart hooks, register dumping, thread duplication, context switch sequencing, and several user-visible prctl/ABI controls.
- Serves as the central integration point for per-thread architectural state such as FPSIMD/SVE/SME, PAC, GCS, MTE, POE, tagged addresses, SSBS, and timer trap behavior.

## Important APIs/Data Structures
- Power/restart hooks: `machine_shutdown()`, `machine_halt()`, `machine_power_off()`, `machine_restart()`.
- Thread lifecycle: `flush_thread()`, `arch_dup_task_struct()`, `copy_thread()`, `arch_release_task_struct()`.
- Context switch core: `__switch_to()`, plus helpers `tls_thread_switch()`, `ssbs_thread_switch()`, `gcs_thread_switch()`, `cntkctl_thread_switch()`, `permission_overlay_switch()`, `update_sctlr_el1()`.
- ABI controls: `arch_setup_new_exec()`, `set_tagged_addr_ctrl()`, `get_tagged_addr_ctrl()`, `get_tsc_mode()`, `set_tsc_mode()`.
- Per-CPU shadow for EL0 exception entry: `__entry_task`.

## Control Flow
- Thread creation in `copy_thread()` splits between normal user tasks and kernel threads, duplicating register state, TLS, optional ZA/GCS state, and initializing `cpu_context` to return through `ret_from_fork`.
- `__switch_to()` performs an ordered sequence of state transitions before the low-level `cpu_switch_to()`: FPSIMD, TLS, breakpoints, context ID, entry-task shadow, Spectre/SSBS state, counter trap policy, PAC, POE, GCS, DSB barrier, MTE, `SCTLR_EL1`, and MPAM.
- `arch_setup_new_exec()` reinitializes per-mm mode flags and per-task architectural features after exec, including 32-bit CPU affinity restrictions, user PAC state, MTE state, and TSC mode.
- Register-dump helpers format pstate differently for AArch32 and AArch64 and strip kernel PAC from LR for readable diagnostics.

## Dependencies
- Depends on broad arm64 architecture services: cpufeatures, FPSIMD/SVE/SME, MTE, GCS, MPAM, pointer authentication, hw breakpoints, EFI, reboot/power management, stacktrace, and scheduler internals.
- Uses thread flags and task fields as the durable storage for most user-facing architectural state.

## Integration Points
- Called by generic fork/exec/context-switch code, ptrace, signal delivery, prctl, ELF loading, reboot paths, and panic/debug code.
- Shares state protocols with `pointer_auth.c`, `ptrace.c`, `signal.c`, `signal32.c`, and mitigation code in `proton-pack.c`.

## Risks
- Ordering comments are critical: several helpers rely on barriers or preemption-disabled sections so shadow state and hardware state do not diverge.
- Feature interactions are dense; subtle mistakes can leak architectural state across exec/fork or across CPUs.
- Context-switch omissions would manifest as cross-task corruption rather than simple crashes.

## Test/Build Signals
- Build coverage depends heavily on config options such as `CONFIG_ARM64_GCS`, `CONFIG_ARM64_TAGGED_ADDR_ABI`, `CONFIG_ARM64_SME`, and `CONFIG_ARM64_ERRATUM_4193714`.
- Runtime observability comes from fork/exec correctness, prctl behavior, register dumps, hotplug/reboot flows, and warning sites in debug/state-validation helpers.

