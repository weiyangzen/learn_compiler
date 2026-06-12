# Research: sources/linux/arch/x86/kvm/svm/nested.c

## Purpose
`nested.c` is the core implementation of AMD nested virtualization in the SVM backend. It validates L1-provided VMCB12 state, synthesizes and maintains the merged VMCB02 used to run L2, routes exits and events between L0/L1/L2, manages nested MMU/TLB state, supports Hyper-V enlightened nested execution, and exposes migration/save-restore hooks for nested state.

## Important APIs/data structures
- Cached nested guest state lives in `svm->nested.ctl` and `svm->nested.save`, mirroring VMCB12 control/save fields.
- The runnable merged VMCB is `svm->nested.vmcb02`; L1 host state is preserved in `svm->vmcb01`.
- Key entry/exit functions are `nested_svm_vmrun()`, `enter_svm_guest_mode()`, and `nested_svm_vmexit()`.
- Validation logic is centered in `nested_svm_check_cached_vmcb12()`, `nested_vmcb_check_controls()`, and `nested_vmcb_check_save()`.
- MMU integration uses `nested_svm_init_mmu_context()`, `nested_svm_uninit_mmu_context()`, `nested_svm_load_cr3()`, and nested page-fault injection via `nested_svm_inject_npf_exit()`.
- Exit routing uses `nested_svm_exit_special()`, `nested_svm_exit_handled()`, `nested_svm_intercept()`, `nested_svm_exit_handled_msr()`, and `nested_svm_intercept_ioio()`.
- Event routing uses `svm_check_nested_events()`, `nested_svm_inject_exception_vmexit()`, and `nested_svm_triple_fault()`.
- State migration/save-restore is exposed through `svm_get_nested_state()`, `svm_set_nested_state()`, `svm_get_nested_state_pages()`, and the exported `svm_nested_ops` table.

## Control flow
- Initialization starts with `svm_allocate_nested()`, which allocates `vmcb02` and a shadow MSR permission bitmap. `nested_svm_init_msrpm_merge_offsets()` precomputes the MSRPM regions that need merging.
- `nested_svm_vmrun()` is the main VMRUN emulation path. It checks SVM permissions, validates the VMCB12 GPA from guest RAX, copies VMCB12 into cached form, advances RIP past VMRUN, snapshots the L1 host state into VMCB01, marks a nested run pending, and then enters guest mode.
- `enter_svm_guest_mode()` switches the active VMCB from VMCB01 to VMCB02, prepares control state in `nested_vmcb02_prepare_control()`, prepares save state in `nested_vmcb02_prepare_save()`, reloads CR3/MMU context, requests nested-state pages when needed, enables GIF, refreshes APICv, and propagates Hyper-V nested VM/VP IDs.
- `nested_vmcb02_prepare_control()` merges host and guest interrupt state, TSC offsets, pause filter controls, RAP/LBR/VGIF/VNMI state, MMU/TLB requests, and intercepts. `nested_vmcb02_recalc_intercepts()` performs the actual host/L1 intercept merge, including special cases for pause handling and virtual VMLOAD/VMSAVE.
- MSR interception is optimized by `nested_svm_merge_msrpm()`, which merges only the MSRPM chunks that might contain pass-through zeros and supports a Hyper-V enlightenment shortcut when L1 marks the nested enlightenments area clean.
- On VM exit from L2, `nested_svm_exit_special()` first decides whether the exit must be handled by L0 regardless of L1 intercepts, e.g. host exceptions, host APF handling, or Hyper-V L2 TLB flush hypercalls.
- `nested_svm_exit_handled()` and `nested_svm_intercept()` then decide whether the exit should be reflected to L1 or kept by L0 based on VMCB12 intercepts and guest I/O/MSR bitmaps.
- `nested_svm_vmexit()` copies processor-written state back into VMCB12, leaves guest mode, restores L1 architectural state from VMCB01, tears down nested MMU state, reestablishes L1 TSC/interrupt/GIF state, clears nested-run bookkeeping, and requests APICv re-evaluation.
- Nested event injection is managed outside the raw exit path. `svm_check_nested_events()` decides whether INIT, exception, SMI, NMI, or IRQ should be reflected to L1, deferred, or delivered directly to L2 depending on nested-run-pending and reinjection state.
- Userspace migration/save-restore flows are handled by `svm_get_nested_state()` and `svm_set_nested_state()`, which serialize/restore the nested state header plus a full VMCB image and re-run the same validation and VMCB02 preparation logic used by live VMRUN.

## Dependencies
- Depends on KVM x86 core, MMU, LAPIC, CPUID, SMM, and emulation helpers through `mmu.h`, `x86.h`, `lapic.h`, `cpuid.h`, `smm.h`, and `kvm_emulate.h`.
- Uses SVM core helpers from `svm.h` for VMCB switching, intercept manipulation, GIF/VNMI handling, LBR virtualization, and TSC scaling.
- Integrates with Hyper-V nested enlightenments through `hyperv.h` and generic Hyper-V helpers such as `kvm_hv_verify_vp_assist()` and nested TLB flush support.
- Depends on common KVM request machinery for `KVM_REQ_EVENT`, `KVM_REQ_APICV_UPDATE`, `KVM_REQ_TLB_FLUSH_CURRENT`, `KVM_REQ_MMU_SYNC`, `KVM_REQ_TRIPLE_FAULT`, and `KVM_REQ_GET_NESTED_STATE_PAGES`.

## Integration points
- The file is the SVM implementation behind the generic nested-virtualization hooks published as `struct kvm_x86_nested_ops svm_nested_ops`.
- It integrates with the MMU layer by swapping between root, guest, and nested MMU contexts and by translating nested page faults into synthetic `SVM_EXIT_NPF` exits for L1.
- It integrates with APICv/AVIC by inhibiting nested APICv behavior until guest-mode transitions are complete and by requesting APICv refreshes when entering or leaving nested execution.
- It integrates with Hyper-V enlightenments for nested flush handling and synthetic post-flush exits.
- It integrates with userspace migration through `KVM_GET_NESTED_STATE`/`KVM_SET_NESTED_STATE` semantics encoded in `svm_get_nested_state()` and `svm_set_nested_state()`.

## Risks
- Nested correctness depends on keeping three different views aligned: cached VMCB12 state, live VMCB02 run state, and preserved VMCB01 host/L1 state. A missed synchronization point can corrupt L1 or L2 execution.
- The intercept merge logic is security-sensitive because it decides whether L0 or L1 receives exits. Errors can expose host-owned exits to L1 or hide L1-requested exits.
- TLB/MMU handling is explicitly marked conservative in `nested_svm_transition_tlb_flush()`. The TODO comments show known complexity around conditional flushing and remote ASID invalidation.
- Hyper-V enlightenment shortcuts can skip expensive bitmap work, but only if clean-bit and feature assumptions remain accurate.
- Save/restore paths reuse runtime preparation logic; inconsistent userspace state can still force triple faults or internal errors if validation misses a corner case.

## Test/build signals
- Build-time assertions include `BUILD_BUG_ON()` for nested state sizing and various `WARN_ON`/`WARN_ON_ONCE` checks around VMCB ownership and MSRPM offset generation.
- Runtime tracing includes `trace_kvm_nested_vmenter`, `trace_kvm_nested_intercepts`, `trace_kvm_nested_vmexit_inject`, and `trace_kvm_nested_intr_vmexit`.
- Failure paths surface through `SVM_EXIT_ERR`, injected `#GP`/`#UD`, `KVM_EXIT_INTERNAL_ERROR`, and `KVM_REQ_TRIPLE_FAULT`.
- Hyper-V-specific paths are compiled conditionally with `CONFIG_KVM_HYPERV`, which changes both MSRPM merge behavior and special-exit handling.
