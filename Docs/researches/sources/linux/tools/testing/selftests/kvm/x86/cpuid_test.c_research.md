# Research: sources/linux/tools/testing/selftests/kvm/x86/cpuid_test.c

## Purpose
Tests generic `KVM_SET_CPUID2` and `KVM_GET_CPUID2` behavior, guest-visible CPUID consistency, and post-run restrictions on mutating CPUID leaves.

## Important APIs/Data Structures
Uses `struct kvm_cpuid2`, `struct kvm_cpuid_entry2`, `struct cpuid_mask`, `vcpu_set_cpuid()`, `KVM_GET_CPUID2`, `__vcpu_set_cpuid()`, and helper feature descriptors for OSXSAVE/OSPKE/MAXPHYADDR. `vcpu_alloc_cpuid()` copies the host-side CPUID array into guest memory.

## Control Flow
`main()` creates one vCPU, compares supported and vCPU CPUID entries with dynamic bits masked, passes the CPUID array to the guest, and advances through three guest stages. The guest verifies each CPUID leaf against the actual `cpuid` instruction and checks the maximum KVM leaf. Host code then proves unmodified CPUID can be reset after run, but feature and MAXPHYADDR changes fail. Finally `test_get_cpuid2()` checks `E2BIG` behavior and stable `nent`.

## Dependencies
Depends on KVM CPUID helper infrastructure and x86 processor helpers for CPUID decoding.

## Integration Points
Covers guest CPUID execution, host CPUID ioctl ABI, runtime CR4-induced dynamic CPUID bits, and guest memory allocation.

## Risks
Comparison masks must stay aligned with dynamic CPUID fields; new dynamic leaves can make the test stale.

## Test/Build Signals
Successful completion is clean `UCALL_DONE`; failures appear as guest asserts or ioctl errno mismatches.
