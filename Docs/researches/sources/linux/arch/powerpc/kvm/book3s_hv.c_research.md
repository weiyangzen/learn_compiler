# Research: sources/linux/arch/powerpc/kvm/book3s_hv.c

## Purpose

`book3s_hv.c` is the main hypervisor-mode KVM implementation for Book3S POWER processors. It owns HV vCPU execution, hypercall dispatch, guest exit handling, MMU mode setup, VM/vCPU lifecycle, interrupt and doorbell orchestration, nested virtualization hooks, secure guest integration, debugfs plumbing, and module initialization for the HV backend.

## Important APIs And Data Structures

- Core run/exit path:
  - `kvmppc_vcpu_run_hv()`
  - `kvmhv_run_single_vcpu()`
  - `kvmppc_run_vcpu()`
  - `kvmppc_run_core()`
  - `kvmppc_handle_exit_hv()`
- Hypercall path:
  - `kvmppc_pseries_do_hcall()`
  - `kvmppc_hcall_impl_hv()`
  - `init_default_hcalls()`
- VM lifecycle and backend registration:
  - `kvmppc_core_init_vm_hv()`
  - `kvmppc_core_destroy_vm_hv()`
  - `kvmppc_book3s_init_hv()`
  - `kvmppc_book3s_exit_hv()`
  - `static struct kvmppc_ops kvm_ops_hv`
- MMU and mode management:
  - `kvmhv_setup_mmu()`
  - `kvmhv_configure_mmu()`
  - `kvmppc_update_lpcr()`
  - `kvmppc_setup_partition_table()`
  - `kvmppc_switch_mmu_to_hpt()` / `kvmppc_switch_mmu_to_radix()`
- Interrupt and synthetic device behavior:
  - `kvmppc_inject_interrupt_hv()`
  - `kvmppc_emulate_doorbell_instr()`
  - `kvmppc_fast_vcpu_kick_hv()`
- Key state holders:
  - `struct kvm`
  - `struct kvm_vcpu`
  - `struct kvmppc_vcore`
  - bitmaps such as `default_enabled_hcalls`
  - per-CPU state such as `cpu_in_guest` and preempted-vcore lists

## Control Flow

- Module initialization in `kvmppc_book3s_init_hv()` validates platform capabilities, initializes nested support, subcore tracking, default hypercalls, MMU support, radix support, ultravisor support, and finally publishes `kvmppc_hv_ops`.
- VM creation enters `kvmppc_core_init_vm_hv()`, which allocates or creates an LPID, initializes host/guest LPCR state, establishes radix vs HPT defaults, seeds enabled hypercalls, configures TLB flush behavior, and marks HV mode active on pre-POWER9 systems.
- A vCPU run enters `kvmppc_vcpu_run_hv()`, which validates the vCPU, ensures required host facilities are represented in guest MSR state, saves host/user SPR state, and loops until the guest no longer needs to resume.
- The actual guest execution path forks by CPU generation:
  - POWER9+ primarily uses `kvmhv_run_single_vcpu()`.
  - Older strict-threading systems use `kvmppc_run_vcpu()` and `kvmppc_run_core()` to coordinate a whole virtual core.
- `kvmppc_run_vcpu()` enqueues the vCPU on its `kvmppc_vcore`, synchronizes runnable state under the vcore lock, sets up MMU readiness if necessary, decides whether the vcore blocks, preempts, or enters the guest, then sleeps or resumes based on state transitions.
- `kvmppc_run_core()` is the older multi-threaded real coordination engine. It prepares runnable threads, validates subcore/topology constraints, selects piggyback opportunities, disables interrupts, enters guest mode, and later unwinds post-guest processing.
- POWER9 single-vCPU entry in `kvmhv_run_single_vcpu()` prepares MMU state, VPA state, local PACA guest state, interrupt injection/MER handling, timer state, SRCU protection, guest-state tracing, and finally calls the low-level guest entry helper `kvmhv_p9_guest_entry()`.
- After guest exit, `kvmppc_handle_exit_hv()` classifies the trap: cheap resume for timer/external/HMI-like exits, machine-check reflection or userspace exit for FWNMI, emulation for debug or doorbell instructions, facility-unavailable repair, page-fault or passthrough completion, or userspace exits on unsupported conditions.
- Hypercalls re-enter through `kvmppc_pseries_do_hcall()`, which checks the enabled-hcall bitmap, dispatches many PAPR calls directly, routes some to userspace or nested/secure helpers, and returns either `RESUME_GUEST`, `RESUME_HOST`, or an error/userspace exit.
- VM destruction unwinds vcores, MMU mode, LPID/process-table state, secure guest state, nested allocations, and passthrough IRQ mappings.

## Dependencies

- Extensive Linux core dependencies: scheduler, SRCU, debugfs, module, CPU hotplug, IRQ bypass, file/ioctl infrastructure, memory management, and tracing.
- PowerPC architecture interfaces: interrupt, LPCR/LPID/MMU registers, XICS/XIVE, OPAL, ultravisor, hypercalls, PMU, doorbells, HMI, radix/HPT helpers, and PACA-local state.
- Internal KVM PowerPC pieces included via `book3s.h`, `book3s_hv.h`, `book3s_xics.h`, `book3s_xive.h`, and generated tracepoints via `trace_hv.h`.
- Many paths are gated by config or CPU feature checks: `CONFIG_KVM_XICS`, `CONFIG_SPAPR_TCE_IOMMU`, `CPU_FTR_ARCH_300`, `CPU_FTR_HVMODE`, nested HV mode, and secure guest support.

## Integration Points

- Publishes the HV backend through `kvm_ops_hv`, which is the principal integration contract with generic KVM PowerPC code.
- Cooperates with assembly guest entry/exit paths and real-mode helpers through external symbols like `__kvmppc_vcore_entry()` and low-level trap entry routines.
- Uses userspace-facing `KVM_RUN` exits for PAPR hypercalls, debug exits, fail-entry conditions, interrupts, and NMIs.
- Integrates with IRQ bypass, XICS/XIVE interrupt controllers, and OPAL-backed interrupt acknowledgment/completion.
- Connects nested-virtualization and secure-guest subsystems to the main run loop, hypercall surface, and MMU setup logic.
- Exposes tuning and runtime behavior through module parameters such as `dynamic_mt_modes`, `target_smt_mode`, `one_vm_per_core`, and `nested`.

## Risks

- This file mixes multiple execution models: POWER8-style strict vcore scheduling, POWER9 single-thread entry, radix vs HPT MMU, nested HV, and secure guests. Cross-product bugs are plausible because correctness often depends on CPU-feature and config gating.
- Concurrency is central: vcore locks, per-CPU state, SRCU, rcuwait, CPU hotplug locks, and explicit memory barriers are used heavily. Barrier mistakes could manifest as missed wakeups, stale interrupt state, or running with invalid MMU assumptions.
- Exit handling must preserve exact guest architectural state. Misclassification of traps or incorrect resume decisions can yield silent guest corruption or infinite exit/resume loops.
- Hypercall filtering depends on `enabled_hcalls`; incorrect defaults or dispatch logic change guest ABI exposure.
- MMU transitions deliberately stop guest execution by clearing `mmu_ready` and checking `vcpus_running`. Any gap here risks switching MMU mode while vCPUs are active.
- Secure guest teardown and nested guest flows manipulate process tables, LPIDs, and pinned guest memory; failure handling is complex and partially shared with normal VM teardown.

## Test/Build Signals

- Strong build-time variability is visible through many `CONFIG_*` and `CPU_FTR_*` branches, so a single build cannot cover the full behavior space.
- The file exposes explicit runtime diagnostics:
  - `WARN_ON_ONCE` in impossible or dangerous paths
  - ratelimited machine-check logging
  - `KVM_EXIT_FAIL_ENTRY`, `KVM_EXIT_INTERNAL_ERROR`, `KVM_EXIT_NMI`, `KVM_EXIT_DEBUG`, and `KVM_EXIT_PAPR_HCALL` as externally visible behavioral signals
- Tracepoints such as `trace_kvmppc_run_vcpu_enter/exit`, `trace_kvm_guest_enter/exit`, and `trace_kvm_hcall_enter/exit` indicate that tracing is an intended validation path.
- `module_init`/`module_exit` and `MODULE_*` metadata confirm this is the loadable HV backend entrypoint, so successful module initialization is a primary integration checkpoint.
