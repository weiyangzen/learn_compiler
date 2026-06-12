# Research: sources/linux/arch/mips/kvm/vz.c

## Purpose
- Implements the MIPS VZ backend for KVM, covering guest CP0 virtualization, interrupt injection, guest-exit handling, timer virtualization, register access, TLB context management, and per-CPU enablement of hardware virtualization.
- Acts as the concrete `kvm_mips_callbacks` provider once trap-and-emulate support has been replaced by VZ-assisted execution.

## Important APIs/Data Structures
- `last_vcpu[]`, `last_exec_vcpu[]`, and `kvm_vz_guest_vtlb_size` cache per-CPU guest context and negotiated guest VTLB sizing.
- Guest interrupt/timer entry points include `kvm_vz_queue_timer_int_cb()`, `kvm_vz_queue_io_int_cb()`, `kvm_vz_irq_deliver_cb()`, `kvm_vz_irq_clear_cb()`, `kvm_vz_acquire_htimer()`, and `kvm_vz_lose_htimer()`.
- Exit/emulation helpers include `kvm_trap_vz_handle_guest_exit()`, `kvm_trap_vz_handle_gpsi()`, `kvm_trap_vz_handle_gsfc()`, `kvm_trap_vz_handle_hc()`, and the TLB-miss handlers.
- Userspace register enumeration and access flow through `kvm_vz_num_regs()`, `kvm_vz_copy_reg_indices()`, `kvm_vz_get_one_reg()`, and `kvm_vz_set_one_reg()`.
- Lifecycle hooks include `kvm_vz_enable_virtualization_cpu()`, `kvm_vz_disable_virtualization_cpu()`, `kvm_vz_vcpu_init()`, `kvm_vz_vcpu_setup()`, `kvm_vz_vcpu_load()`, `kvm_vz_vcpu_put()`, `kvm_vz_vcpu_run()`, and `kvm_mips_emulation_init()`.

## Control Flow
- Per-CPU enablement sizes and flushes guest/root TLB resources, turns on GuestCtl virtualization features, resets guestid state, and clears stale virtual interrupt state before any VCPU runs.
- VCPU setup seeds architectural reset state in the shadow CP0 image, initializes timer frequency, sets reset vectors, and constrains writable config bits according to host capabilities.
- Each run acquires the guest timer, injects pending interrupts, reloads guest TLB/wired state, enters the architecture-specific VCPU run hook, then saves wired/TLB/timer state on exit.
- Guest exits decode `GuestCtl0.GEXC`, dispatch to instruction or hypercall emulation, and translate success or failure into `RESUME_GUEST`, hypercall handling, or `KVM_EXIT_INTERNAL_ERROR`.
- Register get/set paths expose only architecturally supported CP0 and timer state, with feature-gated index lists for userlocal, badinstr, contextconfig, segments, HTW, MAAR, and KScratch registers.

## Dependencies
- Depends on the generic KVM/MIPS core (`linux/kvm_host.h`) plus local interrupt and trace helpers.
- Heavily coupled to MIPS CP0/TLB/cache/timer primitives from `<asm/...>` headers and to optional Loongson-specific registers when `CONFIG_CPU_LOONGSON64` is enabled.
- Feature gating relies on runtime CPU capability flags such as `cpu_has_vz`, `cpu_has_guestid`, `cpu_guest_has_conf*`, `cpu_has_mips_r6`, and `current_cpu_type()`.

## Integration Points
- Exports the global `kvm_mips_callbacks` pointer used by the wider MIPS KVM subsystem.
- Interacts with host timer, FPU/MSA ownership, guest TLB flushing, userspace `KVM_GET/SET_ONE_REG`, and KVM exit accounting/tracing.
- Bridges architecture-specific guest state into generic KVM run-loop control via `RESUME_GUEST`, `RESUME_HOST`, and `KVM_EXIT_INTERNAL_ERROR` results.

## Risks
- This file owns privileged CP0/TLB/timer state; mistakes can corrupt host execution, misinject interrupts, or expose inconsistent virtual CPU capabilities across cores.
- The guest-VTLB sizing path assumes symmetric wired-entry pressure across CPUs, and it explicitly warns that mismatch would present an inconsistent MMU model to guests.
- Several exit types still fall back to `EMULATE_FAIL` or 'no handler' paths, so unsupported guest behavior escalates to internal errors rather than graceful emulation.

## Test/Build Signals
- Build signal is `kvm_mips_emulation_init()` returning `-ENODEV` unless `cpu_has_vz` and `pgd_reg` allocation prerequisites are satisfied.
- Runtime signals include `pr_info("Starting KVM with MIPS VZ extensions")`, detailed `trace_kvm_*` probes, VCPU stat counters such as `vz_gpsi_exits`, and visible `KVM_EXIT_INTERNAL_ERROR` on bad exits.
- There are no standalone tests in the file; validation comes from successful guest boot, stable timer delivery, correct register enumeration, and absence of TLB/FPU state corruption.
