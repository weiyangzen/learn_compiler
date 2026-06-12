# Research: sources/linux/tools/testing/selftests/kvm/x86/hyperv_extended_hypercalls.c

## Purpose
Tests userspace handling of the Hyper-V extended hypercall `HV_EXT_CALL_QUERY_CAPABILITIES`.

## Important APIs/Data Structures
Uses `HV_EXT_CALL_QUERY_CAPABILITIES`, `HV_ENABLE_EXTENDED_HYPERCALLS`, `KVM_EXIT_HYPERV`, Hyper-V input/output pages, and `run->hyperv.u.hcall`.

## Control Flow
The guest enables Hyper-V, configures the hypercall page, invokes the extended hypercall, and expects the output page to contain a test capability value. The host requires Hyper-V CPUID support, verifies the extended-hypercall CPUID bit, runs to `KVM_EXIT_HYPERV`, writes `EXT_CAPABILITIES` to the output GPA from the exit parameters, sets result success, resumes, and checks `UCALL_DONE`.

## Dependencies
Requires Hyper-V CPUID support and the extended hypercall feature bit.

## Integration Points
Covers guest hypercall setup, KVM's exit-to-userspace Hyper-V hypercall path, GPA-to-HVA translation, and guest-visible output consumption.

## Risks
Only positive userspace completion is tested; negative access control lives in `hyperv_features.c`.

## Test/Build Signals
Skips if extended calls are unsupported. Passes when one `KVM_EXIT_HYPERV` is handled and the guest sees the expected output.
