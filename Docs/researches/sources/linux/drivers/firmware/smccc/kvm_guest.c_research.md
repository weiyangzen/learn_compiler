# Research: sources/linux/drivers/firmware/smccc/kvm_guest.c

## Purpose
This file discovers Arm KVM hypervisor vendor services exposed through SMCCC and records which KVM functions are available to the guest. On arm64 it can also discover target implementation CPU identity data supplied by the hypervisor for errata handling.

## Important APIs/Data Structures
The main state is the read-only-after-init bitmap `__kvm_arm_hyp_services`. Public exports include `kvm_arm_hyp_service_available()`. Initialization functions are `kvm_init_hyp_services()` and, on arm64, `kvm_arm_target_impl_cpu_init()`.

## Control Flow
`kvm_init_hyp_services()` first checks the hypervisor UUID against the KVM vendor UUID using SMCCC. If matched, it invokes the KVM features function, converts the returned registers into a bitmap, logs the detected services, and calls architecture-specific KVM service initialization. The arm64 target-implementation path checks that discovery functions are available, queries implementation version and CPU count, allocates early memory with memblock, fetches MIDR/REVIDR/AIDR tuples per target CPU, and passes them to CPU errata handling.

## Dependencies
The file depends on Arm SMCCC helpers, UUID matching, bitmaps, memblock allocation, PSCI version macros, architecture hypervisor hooks, and arm64 CPU errata interfaces when enabled.

## Integration Points
`psci.c` calls `kvm_init_hyp_services()` after PSCI v1.x SMCCC discovery. Other guest code calls `kvm_arm_hyp_service_available()` to gate use of KVM vendor hypercalls. On arm64, target implementation CPU data integrates with CPU errata matching.

## Risks
Hypervisor feature registers are trusted to describe available services accurately. Target CPU discovery allocates from memblock during init and must free on failure. Unsupported target implementation major versions are ignored. Function IDs outside `ARM_SMCCC_KVM_NUM_FUNCS` correctly return unavailable.

## Test/Build Signals
Runtime signals include the "hypervisor services detected" log under KVM and optional target CPU count logging on arm64. Build requires SMCCC discovery; arm64-specific code additionally requires the target implementation CPU errata support declarations.
