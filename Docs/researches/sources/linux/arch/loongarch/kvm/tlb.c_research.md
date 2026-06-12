# Research: sources/linux/arch/loongarch/kvm/tlb.c

## Purpose
This file contains the LoongArch KVM helpers that invalidate guest-tagged TLB state in root mode, either globally or for a single GPA.

## Important APIs/Data Structures
The only public APIs are `kvm_flush_tlb_all()` and `kvm_flush_tlb_gpa(struct kvm_vcpu *vcpu, unsigned long gpa)`. They operate directly on hardware through `invtlb*` instructions and `CSR_GSTAT`.

## Control Flow
`kvm_flush_tlb_all()` disables local interrupts, issues `invtlb_all(INVTLB_ALLGID, ...)`, and restores interrupts. `kvm_flush_tlb_gpa()` assumes IRQs are already disabled, normalizes the GPA to the hardware granularity used by the invalidation instruction, and invalidates entries for the current guest ID only.

## Dependencies
The implementation depends on architecture TLB helper intrinsics and on `main.c`/`vcpu.c` maintaining the correct guest ID in `CSR_GSTAT`. It is also coupled to the MMU layer, which decides when these flushes are required.

## Integration Points
`main.c` uses `kvm_flush_tlb_all()` during VPID rollover and CPU enable/disable, while `vcpu.c` consumes `KVM_REQ_TLB_FLUSH_GPA` by calling `kvm_flush_tlb_gpa()`. `mmu.c` is the main producer of those flush requests.

## Risks
The flush granularity and guest-ID assumptions must match the hardware semantics exactly. If `CSR_GSTAT` is stale or the GPA masking is wrong, flushes can miss stale translations or over-flush unrelated entries.

## Test/Build Signals
There are no file-local counters. Validation comes indirectly from correct guest memory behavior after mapping changes, migration, or global invalidation events.
