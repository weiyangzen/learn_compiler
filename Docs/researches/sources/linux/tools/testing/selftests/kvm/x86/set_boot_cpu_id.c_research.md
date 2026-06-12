# Research: sources/linux/tools/testing/selftests/kvm/x86/set_boot_cpu_id.c

## Purpose
This test verifies `KVM_SET_BOOT_CPU_ID` behavior: selecting which vCPU is the BSP, rejecting invalid BSP IDs, and rejecting attempts to change the BSP after vCPUs exist or after the VM has run.

## Important APIs/Data Structures
The important KVM API is `KVM_SET_BOOT_CPU_ID`. Guest code reads the BSP bit through `get_bsp_flag()`. Host helpers use `vm_check_cap(KVM_CAP_MAX_VCPU_ID)`, `vm_create()`, `vm_vcpu_add()`, and ucall handling.

## Control Flow
`create_vm()` creates a VM, checks invalid IDs, sets the BSP ID, and adds two vCPUs with BSP or non-BSP guest functions. `run_vm_bsp()` runs both vCPUs for BSP ID 0 or 1. `check_set_bsp_busy()` verifies `EBUSY` after adding a vCPU, while running, and after termination.

## Dependencies
The test requires `KVM_CAP_SET_BOOT_CPU_ID` and standard selftest ucall support. It depends on x86 reset/BSP state being reflected in guest-visible APIC/BSP flag state.

## Integration Points
It integrates VM-level BSP selection with vCPU creation and guest reset state. It also checks error ABI details for `EINVAL` and `EBUSY`.

## Risks
The `run_vcpu()` assertions expect the standard `GUEST_SYNC` payload format used by the selftest framework. Any framework change to sync arguments would affect the test more than the KVM API under test.

## Test/Build Signals
Success is all three BSP selection runs and busy checks completing. Failures are unexpected BSP flags, wrong ioctl errno, or unexpected ucall exit.
