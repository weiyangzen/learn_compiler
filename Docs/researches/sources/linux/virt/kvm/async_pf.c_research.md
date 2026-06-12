# Research: sources/linux/virt/kvm/async_pf.c

## Purpose
Common KVM asynchronous page fault worker support.

## Important APIs/data structures
Defines async PF initialization/deinitialization, per-vCPU setup, worker execution, queue flushing, completion checking, and wake-all handling.

Observed top-level signals: `int kvm_async_pf_init(void)`, `void kvm_async_pf_deinit(void)`, `void kvm_async_pf_vcpu_init(struct kvm_vcpu *vcpu)`, `static void async_pf_execute(struct work_struct *work)`, `static void kvm_flush_and_free_async_pf_work(struct kvm_async_pf *work)`, `void kvm_clear_async_pf_completion_queue(struct kvm_vcpu *vcpu)`, `void kvm_check_async_pf_completion(struct kvm_vcpu *vcpu)`, `int kvm_async_pf_wakeup_all(struct kvm_vcpu *vcpu)`.

## Control flow
Fault work is queued, worker context resolves page availability, completions are added to the vCPU queue, and vCPU-side checks deliver or clean up notifications.

## Dependencies
Uses `linux/kvm_host.h`, slab/module/mmu/sched helpers, local `async_pf.h`, and KVM tracepoints.

## Integration points
Architecture KVM code uses these helpers when async page fault support is selected.

## Risks
Lifetime and locking around vCPU queues and work items are critical; teardown must flush workers before freeing associated memory.

## Test/build signals
Build with `CONFIG_KVM_ASYNC_PF`; runtime signals include async PF tracepoints and successful guest wakeups.
