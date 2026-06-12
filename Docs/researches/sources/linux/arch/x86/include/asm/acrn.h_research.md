# Research: sources/linux/arch/x86/include/asm/acrn.h

## Purpose
This header defines x86 guest interfaces for the ACRN hypervisor, including CPUID leaves, interrupt-handler hooks, and simple hypercall wrappers.

## Important APIs/Data Structures
- CPUID constants `ACRN_CPUID_FEATURES` and `ACRN_CPUID_TIMING_INFO`.
- `acrn_cpuid_base()` detects the hypervisor CPUID base by signature.
- `acrn_get_tsc_khz()` reads ACRN’s timing CPUID leaf.
- `acrn_hypercall0/1/2()` implement VMCALL-based hypercalls with the documented ACRN ABI.

## Control Flow
- The header is mostly inline helpers; callers detect ACRN presence, then issue CPUID or VMCALL operations directly.
- Hypercall wrappers move the hypercall number into `r8` and place up to two arguments in `rdi`/`rsi`.

## Dependencies
- Depends on generic x86 CPUID helpers and on the ACRN hypercall ABI remaining stable.

## Integration Points
- Used by x86 code that needs to interact with ACRN-specific timing or hypercall facilities.
- Declares interrupt-handler registration APIs implemented elsewhere.

## Risks
- Inline assembly relies on the exact calling convention and on compiler register allocation around `r8`.
- If called on non-ACRN systems without proper detection, behavior is undefined at runtime.

## Test/Build Signals
- Runtime validation comes from correct CPUID detection, plausible TSC frequency values, and successful ACRN hypercall execution in ACRN guests.
