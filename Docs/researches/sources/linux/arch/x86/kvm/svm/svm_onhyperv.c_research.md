# Research: sources/linux/arch/x86/kvm/svm/svm_onhyperv.c

## Purpose
`svm_onhyperv.c` enables Hyper-V-specific optimizations when KVM’s SVM backend is itself running under Hyper-V. Its scope is narrow: it configures enlightened TLB flushing and direct-flush support, updates VMCB enlightenment fields for L2 guests, and patches selected function pointers in `svm_x86_ops`.

## Important APIs and data structures
- `svm_hv_enable_l2_tlb_flush(struct kvm_vcpu *vcpu)`: populates Hyper-V VMCB enlightenment fields for nested TLB flushing. It retrieves the partition assist page, stores it in `hv_vmcb_enlightenments`, tags the VM identity with `hv_vm_id`, and marks nested enlightenment state dirty when enabling nested flush hypercalls.
- `svm_hv_hardware_setup(void)`: the file’s public setup entrypoint. It detects Hyper-V nested feature flags and conditionally overrides the SVM backend’s remote TLB flush hooks.
- `struct hv_vmcb_enlightenments`: reached through `to_svm(vcpu)->vmcb->control.hv_enlightenments`; this is the hardware-visible Hyper-V extension area embedded in the VMCB control block.
- External callbacks used for integration: `hv_get_partition_assist_page()`, `hv_get_vp_assist_page()`, `hv_flush_remote_tlbs()`, and `hv_flush_remote_tlbs_range()`.

## Control flow
- `svm_hv_hardware_setup()` is called from `svm_hardware_setup()` in `svm.c` after general SVM and SEV setup.
- If nested paging is enabled and Hyper-V advertises `HV_X64_NESTED_ENLIGHTENED_TLB`, the function logs that enlightened NPT TLB flushing is available and replaces `svm_x86_ops.flush_remote_tlbs` and `.flush_remote_tlbs_range` with Hyper-V implementations.
- If Hyper-V advertises `HV_X64_NESTED_DIRECT_FLUSH`, the function iterates over online CPUs, fetches each VP assist page, and sets the `directhypercall` feature bit. It then installs `svm_hv_enable_l2_tlb_flush` into `svm_x86_ops.enable_l2_tlb_flush`.
- During nested guest preparation, callers can invoke `svm_hv_enable_l2_tlb_flush()`, which fails with `-ENOMEM` if no partition assist page is available; otherwise it updates the current vCPU’s VMCB enlightenment block and marks it dirty when toggling the nested flush hypercall capability.

## Dependencies
- Generic KVM state from `linux/kvm_host.h`.
- Hyper-V interfaces from `asm/mshyperv.h`, local `hyperv.h`, and `kvm_onhyperv.h`.
- SVM-specific helpers/types from `svm.h`, `svm_ops.h`, and `svm_onhyperv.h`.
- Host feature policy from global `npt_enabled` and Hyper-V feature bits in `ms_hyperv.nested_features`.

## Integration points
- The main integration point is mutation of `svm_x86_ops`, making this file a runtime patch layer on top of the primary SVM backend.
- It depends on the VMCB enlightenment layout defined in `svm.h`/AMD SVM structures and the inline setup helpers declared in `svm_onhyperv.h`.
- `svm_flush_tlb_current()` and `svm_flush_tlb_all()` in `svm.c` are written with these Hyper-V overrides in mind and explicitly warn when a non-Hyper-V fallback path is reached unexpectedly.

## Risks
- The file assumes Hyper-V feature flags accurately reflect host behavior. Incorrect detection or partial host support could route KVM into a flush path the underlying hypervisor does not honor correctly.
- `svm_hv_enable_l2_tlb_flush()` mutates hardware-visible VMCB metadata. Failing to mark the enlightenment block dirty when required would leave guest execution using stale enlightenment settings.
- The direct-flush path programs per-CPU VP assist pages only for currently online CPUs. CPU hotplug handling must be covered elsewhere; otherwise later CPUs may miss the `directhypercall` bit.

## Test/build signals
- Build-time signal is primarily successful compilation with Hyper-V-enabled configs; the file is tiny but depends on multiple Hyper-V-specific symbols and VMCB definitions.
- Runtime signals are the `pr_info()` messages announcing “Hyper-V enlightened NPT TLB flush enabled” and “Hyper-V Direct TLB Flush enabled”.
- Error signal from `svm_hv_enable_l2_tlb_flush()` is explicit: `-ENOMEM` when the partition assist page is unavailable.
