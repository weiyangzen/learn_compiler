# Research: sources/linux/arch/x86/kvm/kvm_onhyperv.c

## Purpose
This file implements optimizations for running KVM as an L1 hypervisor on top of Hyper-V. Its main job is to use Hyper-V's guest-mapping flush facilities for remote TLB invalidation and to track the root TDP page-table roots that those flushes should target.

## Important APIs/data structures
- `struct kvm_hv_tlb_range` represents an optional GFN range for partial flushes.
- `hv_flush_remote_tlbs_range()` and `hv_flush_remote_tlbs()` are the public entry points.
- `hv_track_root_tdp()` records per-vCPU and VM-wide root-TDP convergence information.
- Internal helpers `kvm_fill_hv_flush_list_func()`, `hv_remote_flush_root_tdp()`, and `__hv_flush_remote_tlbs_range()` translate KVM state into Hyper-V flush requests.

## Control flow
- Callers request either a full flush or a GFN-ranged flush.
- The implementation grabs `kvm->arch.hv_root_tdp_lock`, checks whether the VM has converged on a single valid root TDP, and either flushes that one root or iterates all vCPUs to flush multiple distinct roots.
- When multiple roots are seen, the code keeps a cached candidate root only as an optimization and resets the VM-wide cache back to `INVALID_PAGE` if convergence is lost.
- `hv_track_root_tdp()` updates the per-vCPU root and invalidates the shared fast-path root when a vCPU diverges from it.

## Dependencies
- Depends on Hyper-V host support from `asm/mshyperv.h`, KVM's TDP/MMU state in `struct kvm_arch` and `struct kvm_vcpu_arch`, and the active `kvm_x86_ops.flush_remote_tlbs` selection.
- Uses spinlocks and KVM's vCPU iteration helpers.

## Integration points
- Intended to be installed as the x86 backend's remote-TLB flush implementation when running under Hyper-V.
- Nested and TDP MMU code can call the exported flush helpers without knowing the Hyper-V-specific details.
- The root-tracking helper is meant to be called whenever a vCPU switches to a different root TDP.

## Risks
- Correctness depends on the tracked root matching the currently active TDP roots. Bad tracking would cause incomplete remote flushes.
- The multi-root loop stops early on certain failures after detecting more than one valid root, which is pragmatic but complex to reason about.
- The optimization is conditional on Hyper-V actually backing `kvm_x86_ops.flush_remote_tlbs`; using the tracker outside that mode would be misleading.

## Test/build signals
- Exported symbols mark this as a reusable backend service inside KVM.
- The file is small and tightly scoped, which makes it a good target for focused tests around root convergence and ranged flush behavior.
