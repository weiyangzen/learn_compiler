# Research: sources/linux/tools/testing/selftests/kvm/x86/platform_info_test.c

## Purpose
Tests `KVM_CAP_MSR_PLATFORM_INFO`, verifying userspace can control guest access to `MSR_PLATFORM_INFO`.

## Important APIs/Data Structures
Uses `MSR_PLATFORM_INFO`, mask `MSR_PLATFORM_INFO_MAX_TURBO_RATIO`, `KVM_CAP_MSR_PLATFORM_INFO`, `vcpu_get_msr()`, and `vcpu_set_msr()`.

## Control Flow
Host creates a vCPU, reads `MSR_PLATFORM_INFO`, sets the max turbo ratio bits, then runs the guest. The guest first syncs with argument true; host enables the VM capability, and the guest reads the MSR and checks the turbo ratio bits are visible. The guest then syncs false; host disables the capability, and the guest verifies RDMSR #GP. It ends with `GUEST_DONE`.

## Dependencies
Requires KVM platform-info MSR capability.

## Integration Points
Exercises VM-scoped capability toggling while the guest is running and vCPU MSR value injection.

## Risks
The test assumes the selected mask bits can be set and later observed when access is enabled.

## Test/Build Signals
Passes when the first guest read succeeds with expected bits and the second read faults with #GP.
