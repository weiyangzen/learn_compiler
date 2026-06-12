# Research: sources/linux/tools/testing/selftests/kvm/include/x86/processor.h

## Purpose
Provides the primary x86 guest processor support layer for KVM selftests: CPUID feature/property definitions, control-register and MSR helpers, descriptor/state layouts, safe assembly exception fixups, vCPU state helpers, page-table/TDP helpers, and guest interrupt primitives.

## Important APIs/data structures
`struct kvm_x86_cpu_feature`, `struct kvm_x86_cpu_property`, `struct kvm_x86_pmu_feature`, `struct gpr64_regs`, `struct desc64`, `struct kvm_x86_state`, `struct ex_regs`, CPUID helpers, MSR helpers, `KVM_ASM_SAFE`, `rdmsr_safe()`, `wrmsr_safe()`, `vcpu_save_state()`, `vcpu_load_state()`, `vm_install_exception_handler()`, `tdp_*()` helpers, and page-fault/PTE masks.

## Control flow
Host code queries KVM CPUID and configures vCPUs; guest code executes inline assembly to inspect CPU state, safely probe faulting instructions, and communicate failures via guest assertions.

## Dependencies
Relies on KVM UAPI, kernel bit macros, x86 MSR/CPUID constants, and common KVM/test utilities.

## Integration points
Included by most x86-specific KVM selftests and by APIC, VMX, SVM, Hyper-V, SEV, and PMU headers.

## Risks
This is a high-blast-radius header. Register clobbers in safe assembly, CPUID bit encodings, and page-table mask differences between NPT/EPT/native paging are subtle failure points.

## Test/build signals
Broad x86 selftest compilation validates declarations; runtime signals include CPUID gating, safe fault vectors, MSR read/write assertions, and page-table translation tests.
