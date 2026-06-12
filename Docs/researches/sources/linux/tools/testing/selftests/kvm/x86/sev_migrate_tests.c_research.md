# Research: sources/linux/tools/testing/selftests/kvm/x86/sev_migrate_tests.c

## Purpose
This selftest validates SEV encrypted-context move and copy operations. It covers migration chains, mirror VM creation, locking stress, parameter validation, and destruction ordering.

## Important APIs/Data Structures
The central capabilities are `KVM_CAP_VM_MOVE_ENC_CONTEXT_FROM` and `KVM_CAP_VM_COPY_ENC_CONTEXT_FROM`. Helper constructors create SEV or SEV-ES VMs through `sev_vm_init()`, `sev_es_vm_init()`, `sev_vm_launch()`, and bare auxiliary VMs. Mirror command validation uses SEV ioctls including `KVM_SEV_GUEST_STATUS`, `KVM_SEV_DBG_DECRYPT`, and `KVM_SEV_LAUNCH_UPDATE_VMSA`.

## Control Flow
`main()` requires SEV and migration/copy capabilities, detects SEV-ES, and runs move and copy suites. Move tests migrate from source to destinations and assert the source is dead afterward. Locking tests launch multiple threads repeatedly moving contexts. Parameter tests assert invalid source/destination combinations fail. Mirror tests copy context before adding vCPUs and verify allowed commands.

## Dependencies
The file depends on AMD SEV support, optional SEV-ES, pthreads, Linux PSP SEV headers, and selftest SEV helpers.

## Integration Points
It integrates KVM VM capabilities with SEV firmware state, vCPU creation, VMSA update requirements, and VM lifecycle management.

## Risks
The locking test is stress-oriented and may not deterministically expose all races. SEV-ES path correctness depends on identical vCPU counts and VMSA update state, which are easy to disturb in helper changes.

## Test/Build Signals
Success is all move/copy chains and invalid-parameter assertions passing. Skips occur when SEV or the relevant KVM capabilities are missing.
