# Research: sources/linux/tools/testing/selftests/kvm/x86/max_vcpuid_cap_test.c

## Purpose
Tests the `KVM_CAP_MAX_VCPU_ID` VM capability and interactions with boot CPU ID and vCPU creation.

## Important APIs/Data Structures
Uses `KVM_CAP_MAX_VCPU_ID`, `KVM_CAP_SET_BOOT_CPU_ID`, `KVM_SET_BOOT_CPU_ID`, and raw `KVM_CREATE_VCPU` ioctls.

## Control Flow
The test creates a barebones VM, queries the maximum supported vCPU ID, verifies setting a value above the supported cap fails, optionally sets boot CPU ID to 2 and verifies max vCPU ID cannot be lower, then sets max vCPU ID to 2. It confirms the cap cannot be set twice, creating vCPU ID 2 fails because the bound is exclusive, high 64-bit IDs fail, and vCPU ID 0 succeeds.

## Dependencies
Depends on KVM VM capability support and optional boot CPU ID capability.

## Integration Points
Validates VM capability ordering and direct vCPU creation ioctls outside the higher-level selftest helpers.

## Risks
The expected exclusivity of the configured max ID must match KVM ABI semantics.

## Test/Build Signals
Passing means each invalid ioctl returns failure and one valid vCPU fd is created and closed.
