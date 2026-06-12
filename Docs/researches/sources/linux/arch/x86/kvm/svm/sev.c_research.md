# Research: sources/linux/arch/x86/kvm/svm/sev.c

## Purpose
`sev.c` is the AMD memory-encryption and protected-state implementation for SVM. It covers classic SEV, SEV-ES, and SEV-SNP guest lifecycles, including hardware capability discovery, ASID allocation and reclamation, launch/update/measurement ioctls, encrypted region tracking, GHCB/VMGEXIT handling, protected VMSA management, SNP guest-request plumbing, RMP state transitions, and teardown paths.

## Important APIs/data structures
- Global policy and hardware state are tracked in module parameters and globals such as `sev_enabled`, `sev_es_enabled`, `sev_snp_enabled`, ASID ranges, `sev_asid_bitmap`, `sev_reclaim_asid_bitmap`, `sev_supported_vmsa_features`, and `snp_supported_policy_bits`.
- Per-VM state centers on `struct kvm_sev_info`, including `active`, `es_active`, `asid`, `handle`, `fd`, guest request buffers, encrypted-region list, mirror-VM list, VMSA feature bits, and SNP context pointers.
- Per-vCPU SEV-ES/SNP state lives under `struct vcpu_svm::sev_es`, including `vmsa`, `ghcb`, scratch-buffer bookkeeping, SNP AP-creation state, and PSC in-flight tracking.
- VM lifecycle entry points include `sev_vm_init()`, `sev_vm_destroy()`, `sev_mem_enc_ioctl()`, `sev_mem_enc_register_region()`, `sev_mem_enc_unregister_region()`, `sev_vm_copy_enc_context_from()`, and `sev_vm_move_enc_context_from()`.
- Hardware lifecycle entry points include `sev_set_cpu_caps()`, `sev_hardware_setup()`, `sev_hardware_unsetup()`, and `sev_cpu_init()`.
- Run-loop and vCPU hooks include `pre_sev_run()`, `sev_init_vmcb()`, `sev_vcpu_create()`, `sev_es_prepare_switch_to_guest()`, `sev_vcpu_after_set_cpuid()`, and `sev_free_vcpu()`.
- GHCB/VMGEXIT handling uses `sev_handle_vmgexit()`, `sev_handle_vmgexit_msr_protocol()`, `sev_es_validate_vmgexit()`, `sev_es_sync_from_ghcb()`, `sev_es_sync_to_ghcb()`, and `sev_es_unmap_ghcb()`.
- SNP page-state and guest-request helpers include `snp_begin_psc_msr()`, `snp_begin_psc()`, `snp_handle_guest_req()`, `snp_handle_ext_guest_req()`, `sev_snp_ap_creation()`, `sev_gmem_prepare()`, `sev_gmem_invalidate()`, and `sev_handle_rmp_fault()`.

## Control flow
- Hardware setup starts in `sev_hardware_setup()`. It verifies CPU prerequisites such as NPT, NRIPS, decode assists, flush-by-ASID, optional SEV-ES/LBRV requirements, initializes PSP/SEV platform state, discovers ASID ranges from CPUID and firmware, partitions ASIDs for SEV/SEV-ES/SNP, and publishes support status through global flags and logs.
- VM type setup begins in `sev_vm_init()`, which marks VM capabilities based on `kvm->arch.vm_type` and sets `need_init` for SEV-class VMs. Userspace then enters through `sev_mem_enc_ioctl()`, whose switch dispatches all SEV/SEV-ES/SNP commands while holding `kvm->lock`.
- Guest initialization funnels through `__sev_guest_init()`: it validates flags, GHCB versions, and VMSA features; marks the VM active; allocates an ASID via `sev_asid_new()`; initializes firmware platform state; allocates run-CPU tracking; creates SNP guest-request bounce pages when needed; and inhibits APICv for encrypted guests.
- Classic SEV launch flows go through `sev_launch_start()`, `sev_launch_update_data()`, `sev_launch_update_vmsa()`, `sev_launch_measure()`, and `sev_launch_finish()`. These commands copy user blobs, pin and flush user memory as needed, issue PSP firmware commands, and transition VMSAs to protected state.
- SEV-ES VMSA enablement uses `sev_es_sync_vmsa()` to materialize guest architectural state into the separate VMSA page, then `__sev_launch_update_vmsa()` encrypts that page in place through firmware and marks guest FPU/register state as protected.
- Runtime execution uses `pre_sev_run()` to assign the guest ASID to the VMCB, track CPUs that have run the guest, and request a TLB flush when the same ASID is used with a different VMCB or CPU.
- VMCB/vCPU setup is layered: `sev_init_vmcb()` enables SEV intercept policy, suppresses fault-based emulation paths that require plaintext instruction access, and delegates to `sev_es_init_vmcb()` for SEV-ES-specific GHCB, VMSA, and intercept behavior. `sev_vcpu_create()` allocates a separate VMSA page for SEV-ES guests.
- GHCB handling starts in `sev_handle_vmgexit()`. It either handles the GHCB MSR protocol or maps the GHCB page, imports guest-supplied fields via `sev_es_sync_from_ghcb()`, validates the request in `sev_es_validate_vmgexit()`, and then dispatches MMIO, string I/O, AP reset hold, AP creation, PSC, guest request, extended guest request, hypercall-like, or termination paths.
- SNP guest requests are serialized by `guest_req_mutex`. `snp_handle_guest_req()` copies the request page into a bounce buffer, invokes `SEV_CMD_SNP_GUEST_REQUEST`, copies the firmware response back to guest memory, and reports firmware errors through GHCB completion status. `snp_handle_ext_guest_req()` optionally exits to userspace with `KVM_EXIT_SNP_REQ_CERTS` before completing attestation-related requests.
- SNP page-state change flows use two mechanisms: the GHCB MSR single-range PSC path (`snp_begin_psc_msr()`) and the GHCB buffer multi-entry PSC path (`snp_begin_psc()` / `snp_complete_one_psc()`), both of which forward `KVM_HC_MAP_GPA_RANGE` requests to userspace and resume guest execution on completion.
- Private-memory/RMP integration is handled by `sev_gmem_prepare()`, `sev_gmem_invalidate()`, and `sev_handle_rmp_fault()`, which assign or split RMP entries, convert pages between private/shared states, and zap mappings when page-size assumptions change.
- Teardown goes through `sev_vm_destroy()`: it frees mirrored relationships or encrypted regions, cleans up SNP guest-request buffers, decommissions SNP contexts or unbinds classic SEV ASIDs, and finally marks the ASID reclaimable through `sev_asid_free()`. Global shutdown uses `sev_hardware_unsetup()` to flush reclaimable ASIDs, drop misc-cgroup capacities, and shut down the SEV platform.

## Dependencies
- Uses the PSP/SEV firmware stack through `<linux/psp.h>`, `<linux/psp-sev.h>`, `<asm/sev.h>`, and firmware command helpers such as `sev_do_cmd()`, `sev_platform_init()`, and `sev_issue_cmd_external_user()`.
- Depends on generic KVM x86/SVM/MMU infrastructure through `svm.h`, `svm_ops.h`, `mmu.h`, `x86.h`, and `cpuid.h`.
- Integrates with kernel memory-management primitives for pinning, page accounting, gmem/private-memory backends, and RMP manipulation.
- Uses GHCB and SNP ABI definitions from `uapi/linux/sev-guest.h` and related architecture headers.
- Relies on misc cgroup accounting, CPU feature detection, FPU/xstate helpers, and MSR access primitives.

## Integration points
- `sev_mem_enc_ioctl()` is the main userspace ABI entry point for KVM's SEV family of ioctls, so this file is the bridge between KVM userspace tooling and PSP firmware commands.
- The file integrates deeply with the SVM run loop through `pre_sev_run()`, `sev_init_vmcb()`, `sev_handle_vmgexit()`, and the SEV-ES host-state save/restore helpers.
- It integrates with private-memory/gmem support for SNP guests, especially when backing pages become private, shared, or need RMP fault recovery.
- It integrates with nested and AP startup flows indirectly through GHCB AP-reset/AP-creation handling and protected VMSA replacement.
- It integrates with cgroup accounting via `misc_cg_try_charge()` and `misc_cg_uncharge()` so SEV ASID consumption participates in kernel resource limits.

## Risks
- This file combines firmware ABI handling, KVM ABI handling, MMU/RMP transitions, and vCPU runtime hooks. A bug can manifest as security failure, guest data loss, unreclaimable pages, or unrecoverable guest termination.
- ASID lifecycle correctness is subtle: reclaim depends on `DF_FLUSH`, `WBINVD`, `sev_deactivate_lock`, and per-CPU `sev_vmcbs` tracking. Missed coordination can reuse an ASID before hardware state is safe.
- Many paths intentionally leak pages or contexts after severe firmware/RMP failures because the pages are no longer safely host-usable. That is correct for safety, but it makes recovery and test cleanup harder.
- GHCB validation is critical. `sev_es_validate_vmgexit()` aggressively rejects malformed inputs because KVM cannot trust encrypted guest state; missing validation would widen the attack surface.
- SNP page-state changes and AP creation depend on guest-provided GPAs, page alignment, and userspace cooperation through `KVM_EXIT_HYPERCALL`/`KVM_EXIT_SNP_REQ_CERTS`; bad coordination can wedge guest boot or page-state progression.

## Test/build signals
- Build-time and boot-time signals are dense: module parameters control feature exposure, while `BUILD_BUG_ON()` and many `WARN_ON_ONCE()` assertions defend ABI and state assumptions.
- Runtime diagnostics include `pr_info`, `pr_warn`, `pr_err`, and many `vcpu_unimpl()` paths for malformed GHCB/VMGEXIT traffic and firmware problems.
- Tracing hooks include `trace_kvm_vmgexit_enter`, `trace_kvm_vmgexit_exit`, `trace_kvm_vmgexit_msr_protocol_enter`, `trace_kvm_vmgexit_msr_protocol_exit`, and `trace_kvm_rmp_fault`.
- Userspace-visible exit signals include `KVM_EXIT_HYPERCALL`, `KVM_EXIT_SNP_REQ_CERTS`, `KVM_EXIT_SYSTEM_EVENT`, `KVM_EXIT_MEMORY_FAULT`, and internal-error exits when nested/SEV support code cannot safely continue.
