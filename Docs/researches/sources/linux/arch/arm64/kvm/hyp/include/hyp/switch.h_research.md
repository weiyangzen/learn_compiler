# Research: sources/linux/arch/arm64/kvm/hyp/include/hyp/switch.h

## Purpose
This header contains most of the inline hyp-side world-switch logic: trap activation/deactivation, FP/SVE lazy switching, timer/sysreg fast-path emulation, abort preparation, and guest-exit fixup before control returns to host code.

## Important APIs/Data Structures
- Trap control helpers include `__activate_cptr_traps*()`, `__activate_traps_common()`, `___activate_traps()`, and their deactivation counterparts.
- FP/SVE paths use `fpsimd_lazy_switch_to_guest()`, `fpsimd_lazy_switch_to_host()`, `kvm_hyp_handle_fpsimd()`, and `kvm_hyp_save_fpsimd_host()`.
- Fast-path exit handlers include `kvm_hyp_handle_sysreg()`, `kvm_hyp_handle_cp15_32()`, `kvm_hyp_handle_dabt_low()`, `kvm_hyp_handle_memory_fault()`, and `kvm_hyp_handle_exit()`.
- Final fixup helpers are `synchronize_vcpu_pstate()`, `__fixup_guest_exit()`, and `__kvm_unexpected_el2_exception()`.

## Control Flow
- Before guest entry, trap-activation helpers program CPTR/CPACR, FGT registers, PMU, HCRX, MPAM, and other EL2 controls based on guest capabilities, nested state, and host workarounds.
- Lazy FP handling traps first use of FP/SVE, temporarily deactivates enough traps to access registers, optionally saves host vector state, restores guest vector state, marks guest ownership, and re-enables the necessary trap mask.
- Fast sysreg and timer handlers directly emulate a handful of traps entirely in hyp, skipping the instruction and avoiding a host exit.
- Abort handlers gather fault metadata and optionally let VGIC CPU-interface emulation consume translated accesses.
- On guest exit, `__fixup_guest_exit()` captures ESR, rewinds HVC PC if an SError is pending, optionally lets a hyp exit handler resolve the trap, and otherwise leaves the exit for host-side `handle_exit.c`.

## Dependencies
- Pulls in `hyp/adjust_pc.h`, `hyp/fault.h`, ARM exception-table support, FPSIMD helpers, nested virtualization, VGIC hooks, timer helpers, and many capability flags.
- Shares data contracts with `sysreg-sr.h`, `debug-sr.h`, `entry.S`, `fpsimd.S`, and host-side `handle_exit.c`.

## Integration Points
- This header is central to both VHE and nVHE world-switch compilation units.
- Hyp exit paths depend on the function-pointer tables passed into `kvm_hyp_handle_exit()` and `__fixup_guest_exit()`.
- Unexpected EL2 exceptions use the local exception table to recover or redirect into panic code in `entry.S`.

## Risks
- This file mixes architecture workarounds, feature toggles, and fast-path emulation; small changes can affect security, performance, or correctness across many trap classes.
- FP/SVE ownership, trap programming, and stage-1/stage-2 ordering are particularly sensitive.
- Because much of the code is `static inline`, many regressions appear only in generated call sites rather than as isolated functions.

## Test/Build Signals
- There are runtime `WARN_ON_ONCE` checks, exception-table recovery paths, and feature-capability guards.
- Real coverage depends on KVM run-loop, vgic CPU-interface, nested KVM, FP/SVE, timer, and abort-path testing across both VHE and nVHE builds.
