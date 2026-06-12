# Research: sources/linux/arch/arm64/kvm/hyp/hyp-entry.S

## Purpose
This file defines the EL2 exception vectors and vector-entry prologues used while running the KVM hypervisor. It routes guest traps, host-side EL2 faults, and Spectre-hardened vector entry to the correct hyp handlers.

## Important APIs/Data Structures
- Primary symbols are `__kvm_hyp_vector` and `__bp_harden_hyp_vecs`.
- Key branch targets are `el1_sync`, `el1_irq`, `el1_error`, `el2_sync`, `el2_error`, and invalid-vector stubs.
- Helper macros include `save_caller_saved_regs_vect`, `restore_caller_saved_regs_vect`, `valid_vect`, `invalid_vect`, `hyp_ventry`, and `generate_vectors`.

## Control Flow
- EL1 sync first special-cases SMCCC workaround HVCs for a fast return-to-guest path; all other guest traps branch to `__guest_exit`.
- EL1 IRQ/FIQ/Error directly encode the corresponding exit reason and branch to `__guest_exit`.
- EL2 sync detects illegal exception returns; recoverable cases branch out as `ARM_EXCEPTION_IL`, while unexpected exceptions call `kvm_unexpected_el2_exception`.
- Vector entry preambles save `x0/x1`, execute `esb`, and optionally apply Spectre BHB mitigations or indirect branch patching.

## Dependencies
- Uses macros from `asm/kvm_asm.h`, `asm/spectre.h`, and SMCCC constants from `linux/arm-smccc.h`.
- Relies on `__guest_exit` from `entry.S` and `kvm_unexpected_el2_exception` from `hyp/include/hyp/switch.h`.

## Integration Points
- This is the actual vector base installed for KVM hyp mode.
- Spectre hardening relies on runtime patching logic outside this file to redirect vector branches appropriately.

## Risks
- Vector preamble size is contractually fixed for patching; any drift breaks `kvm_patch_vector_branch()`.
- Fast-path handling of SMCCC workaround calls must remain side-effect free or guest architectural state will diverge.
- EL2 unexpected-exception recovery is fragile and falls back to hyp panic if fixup table lookup fails.

## Test/Build Signals
- `check_preamble_length` enforces vector preamble size at assembly time.
- Runtime validation mainly appears as successful guest trap routing or, on failure, hyp panic and backtraces.
