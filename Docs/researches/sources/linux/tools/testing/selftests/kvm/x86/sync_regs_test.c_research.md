# Research: sources/linux/tools/testing/selftests/kvm/x86/sync_regs_test.c

## Purpose
This file validates `KVM_CAP_SYNC_REGS` for x86. It checks invalid bit rejection, valid register synchronization to and from `struct kvm_run`, dirty/valid bit behavior, and races while userspace mutates synchronized state.

## Important APIs/Data Structures
The core ABI is `vcpu->run->kvm_valid_regs`, `kvm_dirty_regs`, and `run->s.regs.{regs,sregs,events}`. Harness tests use `KVM_SYNC_X86_REGS`, `KVM_SYNC_X86_SREGS`, and `KVM_SYNC_X86_EVENTS`.

## Control Flow
Guest code loops on an I/O instruction and increments RBX after each exit. Harness tests request invalid fields, request all valid fields, set selected dirty values, clear dirty/valid bits, and compare against ioctl-fetched state. Race tests spawn threads that mutate CR4 or event injection fields while `KVM_RUN` is active.

## Dependencies
The test requires `KVM_CAP_SYNC_REGS` to support all three tested fields and uses pthreads for race coverage.

## Integration Points
It integrates KVM_RUN shared-memory synchronization with traditional `KVM_GET/SET_*` ioctls, event injection validation, `KVM_TRANSLATE`, and state reload after shutdown during races.

## Risks
The empty `compare_sregs()` and `compare_vcpu_events()` mean coverage for those structures is mostly smoke/race based. Race subtests are timing dependent and intended to catch robustness issues, not deterministic data values.

## Test/Build Signals
The harness passes if invalid fields fail with `EINVAL`, RBX and APIC base synchronization behave as expected, and race loops complete without corrupting KVM state or crashing.
