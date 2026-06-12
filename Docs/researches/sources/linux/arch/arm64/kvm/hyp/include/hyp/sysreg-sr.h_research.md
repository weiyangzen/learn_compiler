# Research: sources/linux/arch/arm64/kvm/hyp/include/hyp/sysreg-sr.h

## Purpose
This header provides inline save and restore of host and guest system-register state across KVM world switches, including feature-conditional state such as MTE, PIE/POE, RAS, SCTLR2, and AArch32 banked registers.

## Important APIs/Data Structures
- Context selectors: `ctxt_to_vcpu()`, `ctxt_is_guest()`, `ctxt_mdscr_el1()`, and `ctxt_midr_el1()`.
- Save helpers: `__sysreg_save_common_state()`, `__sysreg_save_user_state()`, `__sysreg_save_el1_state()`, `__sysreg_save_el2_return_state()`, and `__sysreg32_save_state()`.
- Restore helpers: `__sysreg_restore_common_state()`, `__sysreg_restore_user_state()`, `__sysreg_restore_el1_state()`, `__sysreg_restore_el2_return_state()`, and `__sysreg32_restore_state()`.
- Feature predicates: `ctxt_has_mte()`, `ctxt_has_s1pie()`, `ctxt_has_tcrx()`, `ctxt_has_s1poe()`, `ctxt_has_ras()`, and `ctxt_has_sctlr2()`.

## Control Flow
- Save paths collect live EL0, EL1, return-state, and optional feature sysregs into the supplied `struct kvm_cpu_context`.
- Restore paths reverse that process, with special sequencing around speculative-AT workarounds so host and guest stage-1 state is re-enabled safely.
- `to_hw_pstate()` maps virtual EL2 guest state down to a hardware-legal EL1 mode for the `eret` back into the guest.
- `__sysreg_restore_el2_return_state()` programs `ELR_EL2`, `SPSR_EL2`, and `VDISR_EL2`, forcing illegal-return detection if the requested target mode is too privileged.
- AArch32 save/restore covers banked SPSRs plus DACR/IFSR/DBGVCR state only when the guest actually runs in 32-bit mode.

## Dependencies
- Depends on KVM vCPU context layout, host per-CPU context tracking, CPU capability checks, and many sysreg accessor macros.
- Includes kprobes and workaround headers because save/restore sequencing must respect live architectural constraints.

## Integration Points
- World-switch assembly and C glue depend on these helpers to materialize or capture register state around `__guest_enter`.
- Exception and debug handling consume several of the saved fields, especially SPSR/ELR/VDISR and debug-related MDSCR state.

## Risks
- Sysreg sequencing bugs can produce subtle stage-1/stage-2 or feature-state corruption.
- Feature-conditional save/restore must remain symmetric; adding new state on only one side leaks or destroys guest/host state.
- The virtual-EL2-to-hardware-EL1 PSTATE translation is security critical for nested virtualization.

## Test/Build Signals
- The code uses capability checks and explicit safety forcing for illegal return state rather than broad assertions.
- Confidence depends on broad world-switch testing across feature combinations such as MTE, RAS, PIE/POE, nested EL2, and 32-bit guests.
