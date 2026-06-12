# Research: sources/linux/tools/testing/selftests/kvm/s390/resets.c

## Purpose
This s390x selftest verifies KVM VCPU reset semantics for initial, normal, and clear resets. It checks which registers and interrupt state are cleared and which guest-dirtied values survive each reset type.

## Important APIs/Data Structures
The test uses `KVM_S390_INITIAL_RESET`, `KVM_S390_NORMAL_RESET`, `KVM_S390_CLEAR_RESET`, `KVM_S390_SET_IRQ_STATE`, `KVM_S390_GET_IRQ_STATE`, `KVM_GET_REGS`, `KVM_GET_SREGS`, `KVM_GET_FPU`, sync regs in `struct kvm_run`, and one-reg reads for s390 registers such as GBEA, PP, TODPR, CPU timer, clock comparator, and PFTOKEN. `buf[]` stores injected emergency IRQ state.

## Control Flow
Guest assembly dirties CRs, GPRs, FPRs, access registers, and exits via DIAG 501. Each test creates a VM with a nonzero VCPU ID, runs the guest, injects an emergency interrupt, issues one reset ioctl, then calls assertion helpers. Normal reset must clear interrupt and pfault token but preserve selected control and general state. Initial reset additionally restores architected initial CRs, PSW, timers, and related sync regs. Clear reset also zeroes GPRs, ACRs, FPRs, and vector sync state.

## Dependencies
The file depends on s390 KVM reset ioctls, sync-reg support in the selftest run structure, and `KVM_CAP_S390_VCPU_RESETS` for normal and clear reset availability. It uses kselftest for pass/skip reporting.

## Integration Points
The test cross-checks reset results through multiple KVM interfaces: legacy register ioctls, sync regs in the shared run page, and one-reg APIs. IRQ injection before reset validates reset cleanup of pending local interrupt state.

## Risks
Assertions encode precise architectural reset values, so any intentional KVM or architecture-level reset semantic change requires updates. The guest code deliberately does not return after DIAG, so correct exit interception is assumed before reset. Normal and clear tests must be skipped when the VCPU reset capability is absent.

## Test/Build Signals
The kselftest plan has initial, normal, and clear cases. Initial always runs; normal and clear are skipped without `KVM_CAP_S390_VCPU_RESETS`. Passing means all must-clear and must-preserve assertions match the reset type.
