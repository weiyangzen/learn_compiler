# Research: sources/linux/arch/arm64/include/asm/kvm_arm.h

## Purpose
Defines the arm64 KVM architectural register-bit vocabulary used to configure EL2 execution, especially HCR_EL2 and VTCR_EL2 policy for guest and host contexts.

## Important APIs/Data Structures
Important APIs are the aliasing macros from `__HCR(x)` to the modern `HCR_EL2_*` names, flag bundles such as `HCR_GUEST_FLAGS`, `HCR_HOST_NVHE_FLAGS`, `HCR_HOST_VHE_FLAGS`, VTCR helper macros like `VTCR_EL2_LVLS_TO_SL0()`, `VTCR_EL2_FLAGS`, `VTCR_EL2_IPA()`, and address-alignment math like `ARM64_VTTBR_X()`.

## Control Flow
This header is compile-time policy. It first normalizes old KVM naming onto sysreg constants, then groups the HCR bits that a guest or host mode should set, then derives VTCR/SL0/page-size relationships and the entry-level alignment math needed to construct valid stage-2 tables and VTTBR values.

## Dependencies
Depends on `asm/esr.h`, `asm/memory.h`, `asm/sysreg.h`, and the active arm64 page-size configuration. It also assumes the architectural semantics of HCR_EL2, TCR_EL2, and VTCR_EL2 fields from the ARM ARM.

## Integration Points
Used broadly by KVM host, hyp, MMU, and emulation code when resetting vCPU HCR state, building stage-2 translation registers, validating IPA sizes, and computing guest VTTBR alignment.

## Risks
These bitfields are part of KVM’s core virtualization contract. Wrong guest flags can over-trap, under-trap, or expose incorrect interrupt and cache semantics. Wrong VTCR math can make stage-2 tables architecturally invalid or point VTTBR at misaligned roots.

## Test/Build Signals
Build signals are cross-config compilation for 4K/16K/64K kernels. Runtime signals are successful guest boot, correct EL2 trapping behavior, valid stage-2 mappings across IPA sizes, and no EL2 translation faults caused by bad VTCR/VTTBR programming.
