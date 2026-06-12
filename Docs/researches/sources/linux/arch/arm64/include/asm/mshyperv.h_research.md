# Research: sources/linux/arch/arm64/include/asm/mshyperv.h

## Purpose
Defines the arm64-specific Linux interface to Microsoft Hyper-V, mainly by mapping VP-register access onto Hyper-V hypercalls and publishing the SMCCC function ID used for those calls.

## Important APIs/Data Structures
Key interfaces are `hv_set_vpreg()`, `hv_get_vpreg()`, `hv_get_vpreg_128()`, the MSR-compatible wrappers `hv_set_msr()` and `hv_get_msr()`, the non-nested wrappers, and the SMCCC constants `HV_SMCCC_FUNC_NUMBER` and `HV_FUNC_ID`.

## Control Flow
The header declares that arm64 Hyper-V register access must go through a hypercall path rather than direct MSR instructions. Generic code can still call MSR-named helpers because the inline wrappers redirect them to the VP-register hypercall implementation. Nested helpers are trivial because nested Hyper-V is unsupported on arm64.

## Dependencies
Depends on `linux/arm-smccc.h`, Hyper-V protocol headers in `hyperv/hvhdk.h`, and the generic `asm-generic/mshyperv.h` layer.

## Integration Points
Used by the Hyper-V guest support stack on arm64 whenever it needs to read or write VP registers or call into vendor hypervisor services via SMCCC.

## Risks
This is part of a hypervisor ABI. Wrong function IDs or register-number handling can break Hyper-V integration completely, while the nested-noop wrappers must stay aligned with higher-level assumptions that nested virtualization is unavailable.

## Test/Build Signals
Signals are successful Hyper-V guest boot on arm64 and functioning access to synthetic timers, interrupt state, or other VP-register-backed services.
