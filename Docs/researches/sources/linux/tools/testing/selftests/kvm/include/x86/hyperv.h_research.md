# Research: sources/linux/tools/testing/selftests/kvm/include/x86/hyperv.h

## Purpose
Defines Hyper-V CPUID leaves, MSRs, feature bits, hypercall constants, VP assist structures, and helper APIs for x86 KVM selftests.

## Important APIs/data structures
`HV_X64_MSR_*`, Hyper-V feature macros using `KVM_X86_CPU_FEATURE`, hypercall IDs/status/options, `__hyperv_hypercall()`, `hyperv_hypercall()`, `hyperv_write_xmm_input()`, `struct hv_vp_assist_page`, `struct hyperv_test_pages`, CPUID helpers, and `kvm_hv_cpu_has()`.

## Control flow
Tests expose Hyper-V CPUID/MSRs to a guest, write required MSRs, issue `vmcall` hypercalls, and inspect status or exceptions.

## Dependencies
Requires x86 `processor.h` concepts through included contexts and KVM CPUID feature encoding.

## Integration points
Used by Hyper-V enlightenment tests and by eVMCS helpers.

## Risks
Hypercall ABI uses specific registers and may clobber them. Fast hypercalls with XMM input require precise SSE register setup.

## Test/build signals
Runtime tests validate CPUID exposure, MSR behavior, hypercall status, and VP assist page enablement.
