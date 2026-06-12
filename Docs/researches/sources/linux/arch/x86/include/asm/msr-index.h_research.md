# Research: sources/linux/arch/x86/include/asm/msr-index.h

## Purpose
Acts as the canonical catalog of x86 Model Specific Register numbers and their associated bit definitions across Intel, AMD, VMX, MCE, PAT, CET, power-management, tracing, and confidential-computing features.

## Important APIs/Data Structures
- Defines thousands of `MSR_*` constants covering architectural registers such as EFER, SPEC_CTRL, PAT, MTRRs, PMU state, VMX controls, MCE banks, Hyper-V/SEV state, and vendor-specific performance or policy MSRs.
- Provides bit helpers like `EFER_*`, `SPEC_CTRL_*`, `ARCH_CAP_*`, `DEBUGCTLMSR_*`, `CET_*`, `TSX_CTRL_*`, `PAT_VALUE(...)`, and many field extractors for HWP, LBR, and RTIT state.
- Includes derived helper macros such as `MSR_IA32_MCx_*()` and `MSR_AMD64_SMCA_MCx_*()` for indexed bank access.

## Control Flow
- The header is declarative only. Its 'control flow' is compile-time symbol selection: consumers rely on the correct constant family for the active CPU feature or vendor path.

## Dependencies
- Depends on `linux/bits.h` for generic bit and mask construction.

## Integration Points
- This is a foundational include for `msr.h`, KVM, speculative-mitigation code, MCE handling, memory-encryption code, PMU/perf support, and low-level CPU feature management.
- Because it mixes architectural and vendor-specific definitions, it is often the single source of truth that keeps independent x86 subsystems numerically aligned.

## Risks
- The breadth of this file is the risk: stale or wrong MSR numbers propagate silently into widely separated subsystems.
- Some constants represent model-specific behavior or synthesized guest-visible capabilities, so readers must not assume every definition is universally present on all x86 CPUs.

## Test/Build Signals
- The sheer number of cross-subsystem consumers is the strongest signal that this file is a core x86 contract header.
- Compile success in consumers such as `msr.h`, KVM, MCE, and nospec mitigation code provides the primary build validation.
