# Research: sources/linux/arch/x86/kvm/svm/svm.h

## Purpose
`svm.h` is the internal state-definition header for KVM’s AMD SVM backend. It declares global feature toggles exported from `svm.c`, defines VMCB dirtiness semantics, and provides the core data structures that represent SVM VM state, vCPU state, nested-SVM state, SEV/SEV-ES/SNP state, and per-CPU SVM bookkeeping.

## Important APIs and data structures
- Address helpers `__sme_page_pa()` and `__sme_pa_to_page()`: convert between pages and SME-adjusted physical addresses for memory consumed directly by SVM hardware.
- Global declarations: `npt_enabled`, `nrips`, `vgif`, `intercept_smi`, `vnmi`, `lbrv`, `tsc_aux_uret_slot`, and `svm_x86_ops`. These let other SVM units observe runtime feature policy and patch the backend ops table.
- VMCB clean-bit enum and masks: `VMCB_INTERCEPTS` through `VMCB_SW`, `VMCB_ALL_CLEAN_MASK`, and `VMCB_ALWAYS_DIRTY_MASK`. They define which VMCB regions can be cached and how software forces hardware-visible state refresh.
- `struct kvm_sev_info`: per-VM SEV/SEV-ES/SNP metadata including ASID/handle/policy state, registered regions, GHCB protocol level, migration tracking, SNP request/response bounce buffers, and CPU-run tracking.
- `struct kvm_svm`: wraps generic `struct kvm` with SVM VM-global state, mainly AVIC tables and optional `sev_info`.
- Cached VMCB structures `struct vmcb_save_area_cached` and `struct vmcb_ctrl_area_cached`: compact mirrors of save/control fields used by nested-SVM logic when merging or caching L1/L2 state.
- `struct svm_nested_state`: nested-virtualization state for vmcb02, hsave/vm_cr MSRs, vmcb12 GPA tracking, merged MSR permission maps, cached control/save fields, and flags governing bitmap recalculation.
- `struct vcpu_sev_es_state`: SEV-ES/SNP-specific per-vCPU state such as VMSA, GHCB mapping, scratch areas, page-state-change progress, and VMSA synchronization.
- `struct vcpu_svm`: the concrete vCPU container. It holds the active VMCB pointer, `vmcb01`, current VMCB selection, ASID, TSC/speculation state, MSR bitmap pointer, nested state, NMI/soft-interrupt bookkeeping, AVIC state, SEV-ES state, and guest-state-loaded flags.
- `struct svm_cpu_data`: per-CPU SVM backend state including ASID generation, host save area pointer/physical address, SEV VMCB table, and speculation-mitigation state.
- Inline helpers: `to_kvm_svm()`, `to_kvm_sev_info()`, `to_svm()`, `is_sev_guest()` / `is_sev_es_guest()` / `is_sev_snp_guest()`, `vmcb_mark_*()`, `vmcb12_is_dirty()`, `svm_is_vmrun_failure()`, and VMCB intercept bit helpers.

## Control flow
- This header itself does not drive execution, but it defines the state transitions that `svm.c`, `svm_onhyperv.h`, nested-SVM code, and SEV code rely on.
- Guest-entry code marks VMCB regions dirty or clean through `vmcb_mark_dirty()`, `vmcb_mark_all_dirty()`, and `vmcb_mark_all_clean()`. Those helpers control whether the next `VMRUN` reuses cached hardware state.
- Nested flows consume `svm_nested_state`, especially cached control/save areas and vmcb02 metadata, to synthesize the effective L2 execution state without continuously copying raw VMCBs.
- Runtime feature checks branch through inline helpers such as `is_sev_es_guest()` and `svm_is_vmrun_failure()`, allowing hot-path C and assembly code to use compile-time-friendly predicates.
- Intercept helpers (`vmcb_set_intercept`, `vmcb_clr_intercept`, `vmcb_is_intercept`) abstract the packed intercept bitmap layout defined by AMD SVM hardware.

## Dependencies
- Linux KVM type and host headers: `linux/kvm_types.h`, `linux/kvm_host.h`.
- Kernel bit helpers and architecture headers: `linux/bits.h`, `asm/svm.h`, `asm/sev-common.h`.
- Local KVM x86 headers: `cpuid.h` and `kvm_cache_regs.h`.
- Multiple structures here depend on optional config blocks, especially `CONFIG_KVM_AMD_SEV` and Hyper-V-enabled `hv_vmcb_enlightenments`.

## Integration points
- `svm.c` is the primary consumer: it allocates `struct vcpu_svm`, updates `vcpu_svm` fields during guest run/exit, manipulates VMCB clean/intercept bits, and reads global feature flags declared here.
- `svm_onhyperv.h` relies on the `hv_enlightenments` union embedded in `struct vmcb_ctrl_area_cached` and on `to_svm()` to reach the current VMCB.
- `vmenter.S` depends on layout-derived offsets generated from `struct vcpu_svm` and related embedded state.
- Nested-SVM and SEV support code depend on `svm_nested_state`, `vcpu_sev_es_state`, and `kvm_sev_info` to exchange guest state across files.
- `svm_ops.h` and other SVM helpers use the address-conversion and intercept-manipulation primitives to prepare hardware-facing data.

## Risks
- This header defines ABI-like internal layouts for both C and assembly consumers. Field reordering in `struct vcpu_svm`, `struct svm_cpu_data`, or VMCB cache structures can silently break generated offsets or nested-state assumptions.
- The VMCB clean-bit enum must stay aligned with the hardware/control-area interpretation and the aggregate `VMCB_ALL_CLEAN_MASK`; mismatches can cause stale state to survive guest entry.
- Conditional compilation changes structure shape and helper semantics. SEV/Hyper-V feature combinations can therefore produce subtle configuration-specific bugs if call sites assume fields exist or behave identically across configs.
- `svm_is_vmrun_failure()` intentionally handles Hyper-V guests differently because bits 63:32 of `exit_code` may contain garbage under some virtualized environments; callers that bypass this helper risk misclassifying guest-entry failures.

## Test/build signals
- Build success is a meaningful signal because this header participates in both C compilation and asm-offset generation for `vmenter.S`; inconsistent structure definitions typically break the build.
- `BUILD_BUG_ON` users in dependent code, such as the Hyper-V VMCB enlightenment size check, act as compile-time guards that validate assumptions encoded by these structures.
- There are no direct runtime tests in the header, so runtime validation comes indirectly from successful guest entry/exit, nested virtualization, SEV flows, and tracing/logging in `svm.c`.
