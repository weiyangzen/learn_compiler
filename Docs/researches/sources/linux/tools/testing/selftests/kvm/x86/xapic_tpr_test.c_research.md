# Research: sources/linux/tools/testing/selftests/kvm/x86/xapic_tpr_test.c

## Purpose
This test validates APIC task-priority register behavior in both xAPIC and x2APIC modes. It checks consistency between APIC TPR, APIC PPR, and CR8, and verifies IRQ masking/unmasking through userspace LAPIC state updates.

## Important APIs/Data Structures
The test uses atomic `tpr_guest_irq_sync_val`, APIC TPR/PPR registers, CR8 reads, `struct kvm_lapic_state`, and `struct kvm_sregs`. Host helpers read and set TPR through `KVM_GET_LAPIC`/`KVM_SET_LAPIC`.

## Control Flow
Guest code disables interrupts, enables APIC mode, queues a self-IPI, verifies it is masked while IF is clear, enables interrupts and observes delivery, then syncs twice so the host can set TPR high enough to mask and then low enough to unmask a pending IRQ. Host runs the same scenario once with x2APIC and once with xAPIC hidden from CPUID.

## Dependencies
The test depends on lock-free atomics, APIC helpers, exception handlers, and APIC default GPA mapping for xAPIC mode.

## Integration Points
It integrates guest APIC/CR8 observations with host LAPIC state ioctls and interrupt delivery semantics.

## Risks
The test relies on precise priority math: `IRQ_VECTOR / 16` is the threshold for masking. Any change to APIC priority macros or vector selection affects correctness.

## Test/Build Signals
Success is two test runs reaching `UCALL_DONE`, with TPR/PPR/CR8 equality checks before, during, and after host TPR changes.
