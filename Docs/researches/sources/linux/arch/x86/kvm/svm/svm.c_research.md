# Research: sources/linux/arch/x86/kvm/svm/svm.c

## Purpose
`svm.c` is the main AMD SVM backend for KVM on x86. It owns hardware bring-up and teardown, advertises the SVM implementation through `svm_x86_ops`, allocates and initializes per-VM/per-vCPU state, drives the VMRUN/VMEXIT lifecycle, handles SVM exit reasons, and coordinates optional features such as nested paging, nested virtualization, AVIC, Hyper-V enlightenments, SEV/SEV-ES/SNP, PMU virtualization, and speculation mitigations.

## Important APIs and data structures
- `struct kvm_x86_ops svm_x86_ops`: the backend contract exported to common KVM code. It wires SVM-specific implementations for vCPU creation, register access, interrupt injection, MMU loading, guest entry/exit, TLB flushing, nested virtualization hooks, APICv/AVIC support, and SEV memory-encryption ioctls.
- Global feature/module parameters: `npt_enabled`, `nrips`, `vgif`, `vnmi`, `lbrv`, `tsc_scaling`, `intercept_smi`, pause-filter tunables, and diagnostic flags such as `dump_invalid_vmcb`. These determine both runtime behavior and which CPU capabilities KVM exposes to guests.
- `DEFINE_PER_CPU(struct svm_cpu_data, svm_data)`: per-CPU SVM bookkeeping including ASID generation/counters, the host save-area VMCB used by `VMLOAD`/`VMSAVE`, and SEV VMCB arrays.
- `struct vcpu_svm` and `struct kvm_vmcb_info` from `svm.h`: `svm.c` allocates `vmcb01`, switches between `current_vmcb` targets for nested flows, updates VMCB fields, and mirrors guest register state into KVM’s generic `vcpu->arch` storage.
- Exit dispatch table `svm_exit_handlers[]`: a dense mapping from SVM exit codes to handler functions such as `npf_interception`, `msr_interception`, `vmrun_interception`, `iret_interception`, `bus_lock_exit`, AVIC handlers, and `sev_handle_vmgexit`.
- Key entry points: `svm_hardware_setup()`, `svm_vcpu_create()`, `svm_prepare_switch_to_guest()`, `svm_vcpu_run()`, `svm_handle_exit()`, `svm_invoke_exit_handler()`, `svm_flush_tlb_*()`, and module init/exit functions `svm_init()` / `svm_exit()`.

## Control flow
- Module startup begins in `svm_init()`. It checks CPU support, registers vendor-level init ops through `kvm_x86_vendor_init()`, then exposes `/dev/kvm` by calling common `kvm_init()`.
- `svm_hardware_setup()` is the backend bring-up path. It validates core CPU requirements such as NX, configures TSC scaling, nested virtualization, NPT/MMU parameters, memory-encryption masks, I/O permission maps, SEV hardware state, Hyper-V optimizations, AVIC, vGIF/vNMI/vLS/LBRV capabilities, and per-CPU SVM state via `svm_cpu_init()`.
- VM and vCPU construction flow through `svm_vm_init()`, `svm_vcpu_precreate()`, and `svm_vcpu_create()`. The vCPU path allocates `vmcb01`, initializes SEV and AVIC state, allocates MSR permission bitmaps, and points `svm->vmcb` at the active VMCB via `svm_switch_vmcb()`.
- Before guest entry, `svm_prepare_switch_to_guest()` snapshots host state with `vmsave()`, prepares SEV-ES GHCB/VMSA state when needed, loads TSC-related host-return state, and enables SRSO mitigation bits per CPU.
- `svm_vcpu_run()` prepares architectural registers in the VMCB, handles forced immediate exits and NMI single-step corner cases, calls `pre_svm_run()` for ASID and SEV preparation, and enters the assembly trampoline `__svm_vcpu_run()` or `__svm_sev_es_vcpu_run()` through `svm_vcpu_enter_exit()`.
- On VMEXIT, `svm_handle_exit()` re-synchronizes selected CR state, gives nested-SVM logic a chance to consume the exit, recognizes VMRUN failures, and otherwise dispatches through `svm_invoke_exit_handler()`. Hot exits can take a fastpath if `nrips`/`next_rip` allow it.
- Exit handlers update KVM core state, emulate instructions, inject or requeue events, manage nested RIP fixups, TLB flushes, APIC/interrupt windowing, and SEV or Hyper-V specific behavior. Unexpected exits dump the VMCB and convert the failure into a userspace-visible KVM exit reason.
- Module teardown runs through `svm_exit()`, which calls common `kvm_exit()` and vendor cleanup.

## Dependencies
- Generic KVM x86 core: `kvm_host.h`, `x86.h`, `mmu.h`, `irq.h`, `smm.h`, `cpuid.h`, `pmu.h`, `kvm_cache_regs.h`, and `trace.h`.
- SVM-local headers: `svm.h`, `svm_ops.h`, `svm_onhyperv.h`, plus nested/SEV/AVIC helpers reached through included headers and function calls.
- Architecture support: APIC, MSR, TLB flush, debug register, reboot, FPU, and speculation control headers under `asm/`.
- Optional feature stacks: Hyper-V (`hyperv.h`, `kvm_onhyperv.h`), AMD memory encryption / PSP SEV headers, IOMMU/posted-interrupt plumbing, and tracepoints from `trace/events/ipi.h`.
- Assembly entry code in `vmenter.S` is a hard runtime dependency of `svm_vcpu_enter_exit()`.

## Integration points
- Common KVM invokes nearly all major backend operations indirectly through `svm_x86_ops`; this file is therefore the SVM backend’s public implementation surface even though most functions are `static`.
- `svm_onhyperv.c` can override `svm_x86_ops.flush_remote_tlbs`, `flush_remote_tlbs_range`, and `enable_l2_tlb_flush` during hardware setup.
- `trace.h` events are emitted from hot paths such as `trace_kvm_entry`, nested VMEXIT traces, injected interrupt traces, and APICv accept traces, tying SVM execution into kernel tracing.
- `svm.h` supplies the VMCB layout, vCPU container types, dirtiness helpers, and SEV/SNP state used throughout this file.
- Nested virtualization code is integrated through `svm_nested_ops`, `nested_svm_*` helpers, VMCB switching, and nested exit interception logic.
- SEV/SEV-ES/SNP flows integrate with guest memory encryption ioctls, GHCB/VMSA preparation, VMGEXIT handling, and guest-specific register/state rules.

## Risks
- The file concentrates many architecture- and feature-specific branches; regressions can hide in combinations such as nested SVM plus Hyper-V enlightenments, AVIC plus interrupt-window logic, or SEV-ES plus CR tracking.
- ASID and VMCB clean-bit correctness are critical. `pre_svm_run()` explicitly invalidates cached assumptions when a VMCB migrates CPUs; mistakes here can lead to stale TLB state or invalid hardware reuse.
- Guest/host speculation mitigations are spread across C and assembly. Incorrect sequencing around `spec_ctrl`, SRSO mitigation, or immediate-exit handling can create security or correctness issues that only reproduce on specific microarchitectures.
- The exit dispatch table is large and partly sparse; unsupported or malformed exit codes fall back to dump-and-fail behavior, so indexing or capability mismatches can escalate into hard guest failures.
- SEV-ES guests intentionally bypass some normal control-register and single-step machinery; code paths that assume ordinary VMEXIT observability are risky there.

## Test/build signals
- Build-time signals are strong: the file is guarded by many `CONFIG_*` sections (`CONFIG_KVM_AMD_SEV`, `CONFIG_KVM_SMM`, `CONFIG_CPU_MITIGATIONS`) and feeds the module entrypoints `module_init(svm_init)` / `module_exit(svm_exit)`, so successful compilation requires broad type and symbol consistency across KVM, SVM, SEV, Hyper-V, and AVIC code.
- Runtime self-reporting signals appear via `pr_info()` during hardware setup for nested virtualization, nested paging, TSC scaling, LBR virtualization, vGIF, vNMI, Hyper-V, and PMU enablement; these logs are useful to confirm which branches activated on a given host.
- Failure signals are explicit: unsupported CPUs return `-EOPNOTSUPP`, setup failures unwind through `svm_hardware_unsetup()`, and malformed guest-entry/exit state is surfaced through `KVM_EXIT_FAIL_ENTRY`, `kvm_prepare_unexpected_reason_exit()`, and optional VMCB dumps when `dump_invalid_vmcb=1`.
