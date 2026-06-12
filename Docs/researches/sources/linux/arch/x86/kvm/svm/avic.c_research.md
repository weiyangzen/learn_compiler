# Research: sources/linux/arch/x86/kvm/svm/avic.c

## Purpose
`avic.c` implements AMD AVIC and x2AVIC support for the SVM backend in KVM. Its job is to accelerate local APIC virtualization, avoid unnecessary exits for interrupt delivery, coordinate posted interrupts with the AMD IOMMU, and keep per-vCPU and per-VM AVIC tables coherent as vCPUs run, block, migrate, and toggle APICv state.

## Important APIs/data structures
- Module parameters gate behavior: `avic`, `enable_ipiv`, and `force_avic`.
- VM identification uses the `AVIC_GATAG()` encoding helpers plus the global `svm_vm_data_hash` table keyed by AVIC VM ID.
- Per-VM AVIC state lives in `struct kvm_svm`, especially `avic_logical_id_table`, `avic_physical_id_table`, and `avic_vm_id`.
- Per-vCPU AVIC state lives in `struct vcpu_svm`, especially `avic_physical_id_entry`, `dfr_reg`, `ldr_reg`, `ir_list`, and `ir_list_lock`.
- VMCB integration is handled by `avic_activate_vmcb()`, `avic_deactivate_vmcb()`, and `avic_init_vmcb()`.
- Interrupt delivery helpers include `avic_ring_doorbell()`, `avic_kick_target_vcpus_fast()`, `avic_kick_target_vcpus()`, and `avic_incomplete_ipi_interception()`.
- IOMMU posted-interrupt coordination uses `avic_pi_update_irte()`, `avic_update_iommu_vcpu_affinity()`, `__avic_vcpu_load()`, and `__avic_vcpu_put()`.
- Initialization and teardown entry points are `avic_vm_init()`, `avic_vm_destroy()`, `avic_init_vcpu()`, `avic_hardware_setup()`, and `avic_hardware_unsetup()`.

## Control flow
- Hardware bring-up starts in `avic_hardware_setup()`: it decides whether AVIC should be enabled, detects x2AVIC limits, disables IPI virtualization on affected Zen1/Zen2 systems, and registers the AMD IOMMU GA log notifier.
- VM creation uses `avic_vm_init()` to allocate the logical-ID table, assign a unique AVIC VM ID, and insert the VM into the global hash used by GA log delivery. `avic_alloc_physical_id_table()` allocates the physical-ID table lazily.
- vCPU creation uses `avic_init_vcpu()` and `avic_init_backing_page()` to validate APIC IDs, allocate APIC access state when needed, and seed the physical-ID table entry so broadcasts work even before a vCPU is running.
- When APICv is toggled, `avic_refresh_virtual_apic_mode()` updates logical-ID state, then activates or deactivates AVIC bits in the live VMCB. `avic_refresh_apicv_exec_ctrl()` additionally pushes that state into the physical-ID table and IOMMU metadata for a running vCPU.
- Runtime scheduling transitions go through `avic_vcpu_load()` and `avic_vcpu_put()`. These update the physical-ID table entry, host CPU affinity, `IsRunning`, and synthetic `GA_LOG_INTR` state while holding the vCPU IR list lock so IOMMU IRTE metadata cannot observe stale routing.
- Fast posted-interrupt wakeups use `avic_ga_log_notifier()` for IOMMU GA log interrupts and `avic_ring_doorbell()` for direct host-CPU signaling.
- Failed AVIC hardware deliveries fall back to software in `avic_incomplete_ipi_interception()`, which either emulates the IPI directly or kicks blocked target vCPUs via AVIC-maintained physical/logical destination data.
- Unaccelerated APIC register accesses trap through `avic_unaccelerated_access_interception()`, which either emulates the instruction or updates AVIC-maintained LDR/DFR mapping state before delegating to normal APIC emulation.

## Dependencies
- Includes and depends on SVM core headers: `svm.h`, `lapic.h`, `x86.h`, `irq.h`, and `trace.h`.
- Uses common KVM APIC helpers such as `kvm_apic_send_ipi()`, `kvm_apic_match_dest()`, `kvm_vcpu_apicv_active()`, and `kvm_set_apicv_inhibit()`.
- Uses AMD IOMMU interfaces from `<linux/amd-iommu.h>` and `<asm/irq_remapping.h>`, especially `irq_set_vcpu_affinity()`, `amd_iommu_*guest_mode()`, and the GA log notifier registration.
- Relies on CPU feature detection and x2APIC/x2AVIC constants from x86/SVM headers and MSR helpers from `<asm/msr.h>`.

## Integration points
- The file supplies SVM-side APICv lifecycle hooks used during VM creation, vCPU creation, VMCB initialization, vCPU load/put, blocking, and APIC mode changes.
- It integrates with nested virtualization indirectly by inhibiting APICv in `avic_vcpu_get_apicv_inhibit_reasons()` whenever the vCPU is in guest mode.
- It integrates with the IOMMU posted interrupt path through IRTE metadata updates and GA log wakeups, allowing device interrupts to target running or blocked vCPUs without full VM exits.
- It integrates with x2APIC handling by selectively dropping MSR intercepts in `avic_set_x2apic_msr_interception()` and by supporting hybrid modes where doorbells remain active even if APIC access-page acceleration is disabled.

## Risks
- Correctness depends on tight synchronization between the AVIC physical-ID table, per-vCPU cached entry state, and IOMMU IRTE programming; stale CPU affinity or stale `IsRunning` state can produce missed wakeups or spurious doorbells.
- The code relies on guest APIC IDs aligning with vCPU IDs for several fast paths; oversized or remapped APIC IDs cause APICv inhibition and can silently degrade performance.
- AVIC behavior changes across CPU families and SNP state. `avic_hardware_setup()` explicitly disables some features on problematic CPUs and blocks AVIC entirely on SNP systems missing `HvInUseWrAllowed`.
- The logical destination fast path assumes one-to-one logical-ID mappings when AVIC is active; unexpected guest configurations fall back to slower software matching.

## Test/build signals
- Build-time guards include `static_assert` on GATag packing and `BUILD_BUG_ON()` checks for table sizing and address-mask assumptions.
- Tracing is extensive: `trace_kvm_avic_ga_log`, `trace_kvm_avic_doorbell`, `trace_kvm_avic_kick_vcpu_slowpath`, `trace_kvm_avic_incomplete_ipi`, and `trace_kvm_avic_unaccelerated_access`.
- Runtime diagnostics use `WARN_ON_ONCE()`, `WARN_ONCE()`, and `vcpu_unimpl()` around impossible table states, invalid backing pages, and unexpected IOMMU metadata failures.
- Successful activation is visible through `pr_info("AVIC enabled")` and optional `x2AVIC enabled` logging during hardware setup.
