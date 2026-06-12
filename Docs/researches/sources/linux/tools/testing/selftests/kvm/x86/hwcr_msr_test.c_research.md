# Research: sources/linux/tools/testing/selftests/kvm/x86/hwcr_msr_test.c

## Purpose
Validates KVM's handling of AMD `MSR_K7_HWCR` writable, ignored, and illegal bits.

## Important APIs/Data Structures
Uses `MSR_K7_HWCR`, `_vcpu_set_msr()`, `vcpu_get_msr()`, `vcpu_set_msr()`, and bit masks for ignored bits 3/6/8 and valid bits 18/24.

## Control Flow
`main()` creates a vCPU and iterates over every bit position in `BITS_PER_LONG`. `test_hwcr_bit()` writes a single-bit value, expects failure for bits outside the legal mask and success otherwise, reads the MSR back, and confirms only valid bits persist while ignored bits read as zero. It clears the MSR after every case.

## Dependencies
Depends on KVM MSR get/set helpers and x86 MSR definitions.

## Integration Points
Exercises userspace MSR validation and state retention for an AMD-specific control MSR.

## Risks
Architectural/legal bit definitions can change. The test creates a generic VM and does not explicitly skip non-AMD hosts, relying on KVM behavior for the MSR.

## Test/Build Signals
Passing means each bit has the expected set-msr return and readback value.
