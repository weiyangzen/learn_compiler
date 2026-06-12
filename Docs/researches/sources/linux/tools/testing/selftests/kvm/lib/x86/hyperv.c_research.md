# Research: sources/linux/tools/testing/selftests/kvm/lib/x86/hyperv.c

## Purpose
Adds Hyper-V-specific host and guest helpers for x86 KVM selftests, primarily CPUID setup and allocation of Hyper-V assist pages.

## Important APIs/Data Structures
- `kvm_get_supported_hv_cpuid()` caches system Hyper-V CPUID leaves from `KVM_GET_SUPPORTED_HV_CPUID`.
- `vcpu_set_hv_cpuid()` merges normal supported CPUID with Hyper-V leaves, skipping KVM leaves in `0x40000000..0x400000ff`, then applies the result to a vCPU.
- `vcpu_get_supported_hv_cpuid()` queries Hyper-V CPUID support for a specific vCPU.
- `kvm_hv_cpu_has()` checks a Hyper-V feature in supported CPUID.
- `struct hyperv_test_pages` is allocated and populated by `vcpu_alloc_hyperv_test_pages()` with VP assist, partition assist, and enlightened VMCS pages and GPA/HVA metadata.
- `enable_vp_assist()` writes `HV_X64_MSR_VP_ASSIST_PAGE` and updates `current_vp_assist`.

## Control Flow
CPUID helpers lazily allocate and cache query results. The vCPU CPUID setup builds a combined table once and reuses it for later vCPUs. Hyper-V test pages are guest pages allocated through VM helpers and translated to host/guest physical addresses. VP assist enabling constructs the MSR value from the page physical address and enable bit.

## Dependencies
Includes `processor.h` and `hyperv.h`; relies on KVM ioctls, x86 CPUID utilities, VM allocation/translation helpers, and Hyper-V MSR/page structure definitions.

## Integration Points
Nested VMX and enlightened VMCS tests use `enable_evmcs`, `current_evmcs`, and `current_vp_assist` state from the x86 VMX helpers along with the pages allocated here. Hyper-V feature tests use the CPUID merge path before running guests.

## Risks
The cached merged CPUID is global and assumes supported CPUID contents do not change during the process. Skipping KVM leaves is necessary to avoid conflicting hypervisor identity leaves; changing that range would alter guest-visible hypervisor behavior. VP assist page addresses must satisfy Hyper-V MSR masking requirements.

## Test/Build Signals
Build requires Hyper-V headers and KVM Hyper-V ioctl definitions. Runtime signals are successful `KVM_GET_SUPPORTED_HV_CPUID`, `KVM_CAP_HYPERV_*` usage, and guests observing expected Hyper-V leaves/pages.
