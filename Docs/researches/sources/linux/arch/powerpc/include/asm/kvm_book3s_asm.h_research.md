# Research: sources/linux/arch/powerpc/include/asm/kvm_book3s_asm.h

## Purpose
Shares Book3S-specific KVM definitions with assembly and C code. It defines trap-macro behavior for Book3S handlers and declares host-side state structures that live in PACA or shadow-vCPU storage during guest entry/exit.

## Important APIs/Data Structures
Important pieces are the `DO_KVM` assembly macro, interrupt-controller constants `XICS_XIRR`, `XICS_MFRR`, `XICS_IPI`, thread topology constants `MAX_SMT_THREADS` and `MAX_SUBCORES`, and the C-visible structures `kvm_split_mode`, `kvmppc_host_state`, and `kvmppc_book3s_shadow_vcpu`.

## Control Flow
Assembly control flow uses `DO_KVM` to branch selected exception vectors into `kvmppc_trampoline_*` handlers when `CONFIG_KVM_BOOK3S_HANDLER` is enabled. In C, the structures model the save/restore path: host state is captured in `kvmppc_host_state`, while guest-visible shadow state lives in `kvmppc_book3s_shadow_vcpu`.

## Dependencies
Dependencies include `kvm_asm.h` for interrupt numbers, KVM configuration symbols, PACA conventions, and `struct kvm_vcpu`/`kvmppc_vcore` declarations for the C side. The 64-bit host state also depends on XICS/XIVE physical mappings.

## Integration Points
This file integrates directly with exception entry assembly, PACA layout, split-core scheduling, and PR shadow-vCPU handling. The larger KVM runtime assumes the structure layout exactly matches the assembly save/restore code.

## Risks
The main risk is C/assembly layout drift. A reordered field or changed assumption about which traps route through `DO_KVM` can break guest entry or exception return catastrophically.

## Test/Build Signals
Build signals are mixed C and assembly coverage with `CONFIG_KVM_BOOK3S_HANDLER` and HV support toggled. Runtime validation should include exception routing, host-state restoration, and split-core mode transitions on SMP systems.
