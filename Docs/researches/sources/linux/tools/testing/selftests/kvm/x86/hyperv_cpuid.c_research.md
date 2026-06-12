# Research: sources/linux/tools/testing/selftests/kvm/x86/hyperv_cpuid.c

## Purpose
Verifies `KVM_GET_SUPPORTED_HV_CPUID` output for both vCPU and system ioctls, including eVMCS-dependent leaves and behavior without an in-kernel APIC.

## Important APIs/Data Structures
Uses `KVM_CAP_HYPERV_CPUID`, `KVM_CAP_SYS_HYPERV_CPUID`, `KVM_CAP_HYPERV_ENLIGHTENED_VMCS`, `vcpu_get_supported_hv_cpuid()`, `kvm_get_supported_hv_cpuid()`, and `KVM_GET_SUPPORTED_HV_CPUID`.

## Control Flow
The test first queries a barebones vCPU without irqchip and validates leaf count, function range, zero index/flags/padding, and selected leaf semantics. It then checks the vCPU ioctl's `E2BIG` behavior, repeats with a normal VM, optionally enables eVMCS and checks version bits, and finally tests the system-scoped ioctl if supported.

## Dependencies
Requires Hyper-V CPUID support; eVMCS and system ioctl paths are conditional.

## Integration Points
Checks KVM's Hyper-V feature enumeration, APIC-dependent CPUID bits, SMT-derived sharing bit, and eVMCS exposure.

## Risks
Expected entry count is hard-coded to 10 and may need updates when KVM adds leaves.

## Test/Build Signals
Skip without base capability. Passing means all enumerated entries satisfy the ABI checks and `E2BIG` is reported for zero-sized buffers.
