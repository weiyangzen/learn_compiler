# Research: sources/linux/arch/x86/kernel/cpu/bugs.c

## Purpose
`bugs.c` is the x86 speculation and transient-execution mitigation hub. It translates detected CPU bug bits and command-line policy into concrete mitigations, applies MSR/static-key state, exposes per-task `prctl` controls, updates AP state during bringup, and publishes user-visible vulnerability status through sysfs.

## Important APIs/Data Structures
- Global mitigation state includes `x86_spec_ctrl_base`, per-CPU `x86_spec_ctrl_current`, per-CPU `x86_ibpb_exit_to_user`, `x86_arch_cap_msr`, and the return-thunk pointer `x86_return_thunk`.
- Static keys such as `switch_to_cond_stibp`, `switch_mm_cond_ibpb`, `switch_mm_always_ibpb`, `switch_vcpu_ibpb`, `cpu_buf_idle_clear`, and `switch_mm_cond_l1d_flush` gate fast-path behavior in the scheduler, KVM, and idle paths.
- Each vulnerability family keeps its own enum state and string table, for example MDS/TAA/MMIO/RFDS/SRBDS/GDS/ITS/TSA/VMSCAPE, plus Spectre/Retbleed/SRSO/L1TF control enums.
- Public entry points include `arch_prctl_spec_ctrl_set()`, `arch_prctl_spec_ctrl_get()`, `x86_spec_ctrl_setup_ap()`, `cpu_select_mitigations()`, `cpu_bugs_smt_update()`, `update_srbds_msr()`, `update_gds_msr()`, `retpoline_module_ok()`, `unpriv_ebpf_notify()`, and `x86_virt_spec_ctrl()`.
- Sysfs status flows through `cpu_show_common()` and the exported `cpu_show_*()` helpers for each bug class.

## Control Flow
- Early setup assumes the file-local pattern documented at the top: for each vulnerability, select a mitigation, optionally update it after other choices are known, then apply it.
- `cpu_select_mitigations()` is the orchestration point. It reads and sanitizes `MSR_IA32_SPEC_CTRL`, caches architectural capabilities, prints enabled attack-vector classes, runs all `*_select_mitigation()` callbacks, then runs the dependent `*_update_mitigation()` passes, and finally applies all selected mitigations before alternatives depend on them.
- Runtime task policy uses `arch_prctl_spec_ctrl_set()` and `arch_prctl_spec_ctrl_get()`. Those dispatch to SSB, indirect-branch, and L1D-flush helpers which manipulate thread flags and force immediate MSR refresh for the current task.
- AP bringup uses `x86_spec_ctrl_setup_ap()` to seed `SPEC_CTRL` and AMD SSBD state from the boot CPU choice. Secondary CPU init in `common.c` also calls `update_srbds_msr()` and, when relevant, `update_gds_msr()`.
- SMT state transitions funnel through `cpu_bugs_smt_update()`, which reevaluates warnings and interactions for mitigations whose security model changes when sibling threads are active.
- Sysfs reads call `cpu_show_common()`, which converts current mitigation state into human-readable status strings and includes special cases for virtualization, SMT, and KVM sub-mitigations.

## Dependencies
- Consumes bug bits and CPU capability bits set earlier in CPU identification, especially `boot_cpu_has*()` and `boot_cpu_has_bug()` from `common.c`.
- Uses x86 MSR and speculation-control infrastructure from `asm/spec-ctrl.h`, `asm/msr.h`, `asm/bugs.h`, `asm/cpu.h`, `asm/processor.h`, and TLB helpers.
- Hooks into scheduler and task state through `thread_info` flags, `current`, `sched_smt_active()`, and seccomp support.
- Exports mitigation controls to KVM through `EXPORT_SYMBOL_FOR_KVM` symbols such as `switch_vcpu_ibpb`, `x86_virt_spec_ctrl()`, `gds_ucode_mitigated()`, and L1TF/ITLB state.

## Integration Points
- `common.c` calls `cpu_select_mitigations()` during final CPU init and `x86_spec_ctrl_setup_ap()` during secondary CPU bringup.
- Scheduler and context-switch code rely on the static keys and per-task thread flags established here.
- KVM and virtualization code consume the exported symbols to synchronize host/guest speculation barriers and guest policy.
- Userspace integration appears via `prctl(PR_SET/GET_SPECULATION_CTRL, ...)` and sysfs vulnerability files under the CPU device hierarchy.
- Module loading uses `retpoline_module_ok()` to reject modules that would weaken Spectre v2 hardening.

## Risks
- The file is heavily order-dependent: several update passes explicitly depend on earlier selections, so changing call order in `cpu_select_mitigations()` can silently alter effective policy.
- State is split across MSRs, static keys, per-CPU caches, and per-task flags; partial updates can create transient mismatches that only appear on APs or during context switches.
- Virtualization handling is conservative and subtle. Hypervisors may hide or synthesize capability bits, so “not affected” decisions frequently depend on architectural capability MSRs and guest assumptions.
- Sysfs reporting is policy-sensitive, not just hardware-sensitive. A mistaken mitigation enum can misreport security posture even if hardware support is correct.

## Test/Build Signals
- Build-time signals are the many `CONFIG_*` guards: sysfs visibility requires `CONFIG_SYSFS`, several show-state branches depend on KVM config, and some mitigations compile differently across 32/64-bit or vendor support.
- Runtime validation signals are boot log messages from mitigation selection, the active return-thunk print, and vulnerability strings exposed through sysfs.
- AP correctness signals include successful secondary CPU bringup with `x86_spec_ctrl_setup_ap()`, and KVM-facing behavior for `update_srbds_msr()`/`update_gds_msr()`.
- `prctl` paths are testable by checking returned policy states before and after `PR_SPEC_*` operations and ensuring current-task changes take effect immediately.
