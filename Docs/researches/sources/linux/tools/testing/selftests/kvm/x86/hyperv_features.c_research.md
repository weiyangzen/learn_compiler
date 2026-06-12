# Research: sources/linux/tools/testing/selftests/kvm/x86/hyperv_features.c

## Purpose
Tests `KVM_CAP_HYPERV_ENFORCE_CPUID` by verifying Hyper-V MSRs and hypercalls are available only when their corresponding guest CPUID features are exposed.

## Important APIs/Data Structures
Uses `struct msr_data`, `struct hcall_data`, Hyper-V MSR constants, Hyper-V hypercall constants/status values, `vcpu_set_cpuid_feature()`, `vcpu_clear_cpuid_entry()`, and `KVM_CAP_HYPERV_ENFORCE_CPUID`.

## Control Flow
`guest_test_msrs_access()` iterates stages, creating a fresh VM/vCPU each time, restoring previous CPUID state, enabling enforcement, selecting one MSR read/write scenario, setting necessary CPUID bits, and checking guest #GP or success. `guest_test_hcalls_access()` similarly stages hypercall access checks for post-message, signal-event, debug, TLB flush, IPI, spinlock, XMM fast input, and extended calls.

## Dependencies
Requires Hyper-V CPUID enforcement capability and Hyper-V helper APIs.

## Integration Points
Connects CPUID feature exposure, vCPU capability enabling, guest MSR access, hypercall dispatch, and status-code validation.

## Risks
Large stage tables are maintenance-heavy. Some stages depend on host features like invariant TSC or SynIC capability behavior.

## Test/Build Signals
Passing means all staged MSR and hypercall cases produce expected exceptions or Hyper-V status codes.
